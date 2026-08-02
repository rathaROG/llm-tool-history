<!--
   Copyright 2026 Ratha SIV

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

<div align="center">
  <h1>Tool History</h1>
  <p><strong>Lazy-loaded, lossless context management for LLM external calls</strong></p>
  <p>Keep the active prompt lean. Keep exact past results reachable. Let the model decide when to recall them.</p>
  <p>
    <img alt="Design note" src="https://img.shields.io/badge/status-design%20note-6C63FF" />
    <img alt="Published July 7, 2026" src="https://img.shields.io/badge/published-2026--07--07-2F855A" />
    <img alt="Updated August 2, 2026" src="https://img.shields.io/badge/updated-2026--08--02-2563EB" />
    <a href="./LICENSE"><img alt="Apache 2.0 license" src="https://img.shields.io/badge/license-Apache--2.0-D22128" /></a>
  </p>
</div>

> **Implementation status:** Tool History is implemented in LC, a private desktop LLM client currently being prepared for its first public release. This repository publishes the general design independently of that application.

## Abstract

Tool-using LLM clients accumulate large external results: file contents, command output, web pages, MCP responses, skill text, and sub-agent reports. Replaying every old payload preserves fidelity but consumes context on every request. Dropping results saves context but creates amnesia. Summarization is compact but permanently loses detail.

**Tool History** separates the durable conversation record from the prompt sent to the model:

1. Keep the current turn's results in full while the model is actively using them.
2. After the turn completes, preserve the full results in a lossless archive.
3. Replace those results in future requests with small, provider-valid stubs.
4. Expose a query tool that retrieves exact archived results by stable identifiers.
5. Bound every retrieval so recall cannot immediately recreate the original context problem.

```mermaid
flowchart TB
    subgraph Projection["Default prompt projection"]
        direction LR
        RESULT["External result<br/>full payload"] -->|"active turn"| FULL["Include full result"]
        RESULT -->|"turn completed"| ARCHIVE["Lossless archive"]
        ARCHIVE --> STUB["Insert compact stub"]
        FULL --> MODEL["LLM"]
        STUB --> MODEL
    end

    subgraph Recall["On-demand exact recall"]
        direction LR
        QUERY["tool_history query"] --> LOOKUP["Authorized + bounded lookup"]
        LOOKUP --> SELECTED["Selected exact result"]
    end

    MODEL -.->|"needs old detail"| QUERY
    LOOKUP -.-> ARCHIVE
    ARCHIVE -.-> SELECTED
    SELECTED -.-> MODEL
```

The archive still grows; the **prompt projection** does not grow with full historical payloads. That distinction is the design.

## Contents

- [1. Problem](#1-problem)
- [2. Design space](#2-design-space)
- [3. Tool History design](#3-tool-history-design)
- [4. Query contract](#4-query-contract)
- [5. Protocol and storage requirements](#5-protocol-and-storage-requirements)
- [6. Beyond ordinary tool calls](#6-beyond-ordinary-tool-calls)
- [7. Edge cases and safety](#7-edge-cases-and-safety)
- [8. Evaluation](#8-evaluation)
- [9. Related work and distinct contribution](#9-related-work-and-distinct-contribution)
- [10. Extensions](#10-extensions)

---

## 1. Problem

### 1.1 Tool results become prompt history

A normal tool loop alternates between model requests and external results:

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Model
    participant Tool

    User->>Client: Find error handling in the project
    Client->>Model: messages + tool schemas
    Model-->>Client: call grep(error, src/)
    Client->>Tool: execute grep
    Tool-->>Client: 47 KB of matches
    Client->>Model: messages + 47 KB result
    Model-->>Client: call read_file(server.py)
    Client->>Tool: execute read_file
    Tool-->>Client: 12 KB of source
    Client->>Model: messages + both results
    Model-->>Client: final answer
    Client-->>User: findings
```

The full results are necessary during the active turn: the model cannot reason over bytes it never receives. The problem begins after the turn is finished, when many clients replay those same results on every later request.

### 1.2 Replay grows with the conversation

Let `R` be the average external-result payload added by one completed turn. At the start of turn `t`, a keep-everything client replays approximately `(t - 1) × R` bytes of old results before the new work begins.

```mermaid
flowchart LR
    subgraph Early["Early requests"]
        direction TB
        T1["Turn 1 prompt<br/>0 old payloads"] --> T2["Turn 2 prompt<br/>1 x R replayed"]
        T2 --> T3["Turn 3 prompt<br/>2 x R replayed"]
    end

    subgraph Later["Later requests"]
        direction TB
        T4["Turn 4 prompt<br/>3 x R replayed"] --> T5["Turn 5 prompt<br/>4 x R replayed"]
    end

    T3 --> T4
```

With `R = 300 KB` and a compact stub size `S = 200 B` per completed turn:

| Request begins | Keep everything | Tool History projection |
|---|---:|---:|
| Turn 1 | 0 KB | 0 KB |
| Turn 2 | 300 KB | ~0.2 KB |
| Turn 3 | 600 KB | ~0.4 KB |
| Turn 5 | 1,200 KB | ~0.8 KB |

These values are illustrative prompt bytes, not provider token counts. They exclude ordinary messages, the current turn's full results, provider caching, encoding overhead, and any results explicitly recalled through `tool_history`.

### 1.3 Why replay matters

| Pressure | Effect |
|---|---|
| **Context capacity** | Old payloads compete with instructions, conversation, and current evidence |
| **Attention quality** | Stale logs remain available as distracting evidence |
| **Latency** | Larger requests take longer to serialize, transmit, tokenize, and process |
| **Cost** | Providers may bill repeated input even when caching discounts part of it |
| **Local inference** | Long prompts increase prefill work and memory pressure |

Prompt caching can reduce repeated computation or price, but it does not make the logical prompt smaller. Tool History operates on a different layer: it changes what the model receives while preserving exact data outside the active projection.

---

## 2. Design space

The common strategies make different promises about footprint and recall:

```mermaid
flowchart TD
    START{"What should happen to a<br/>completed external result?"}

    START --> KEEP["Keep full payload in every request"]
    START --> DROP["Remove payload after a policy threshold"]
    START --> SUM["Replace payload with a generated summary"]
    START --> HISTORY["Archive payload; insert stub + query path"]

    KEEP --> KEEP_OUT["Exact recall<br/>Unbounded prompt growth"]
    DROP --> DROP_OUT["Small prompt<br/>Exact result unavailable"]
    SUM --> SUM_OUT["Small prompt<br/>Recall limited by summary"]
    HISTORY --> HISTORY_OUT["Small default prompt<br/>Exact bounded recall on demand"]
```

| Strategy | Default prompt | Exact old result | Model-driven recall | Durable copy required |
|---|---|---|---|---|
| Keep everything | Grows with full payloads | Always present | Not needed | Usually |
| Drop / trim | Small | No | No | Optional |
| Summarize | Small | No | Only summarized facts | Optional |
| Prompt caching | Unchanged | Always present | Not needed | Provider-dependent |
| External memory | Application-specific | Usually | Sometimes | Yes |
| **Tool History** | **Stubs + active results** | **Yes** | **Yes, through a first-class tool** | **Yes** |

Tool History is not a universal replacement for summarization or caching. It is useful when exact historical output may matter later and carrying all of it on every request is wasteful.

---

## 3. Tool History design

### 3.1 Invariants

A conforming implementation should preserve these properties:

1. **Active-turn completeness** — results remain full until their owning turn is sealed.
2. **Lossless durability** — prompt compaction never destroys the archived source payload.
3. **Stable addressability** — every archived result can be identified by conversation, message, call, type, and name.
4. **Self-describing stubs** — the model can see that results exist and how to request them.
5. **Bounded recall** — per-result and total budgets apply to every history response.
6. **Protocol validity** — projected messages remain valid for the selected provider's tool-call protocol.
7. **Authorization preservation** — history retrieval cannot cross a conversation, tenant, or user boundary.
8. **Lifecycle consistency** — deleting, branching, or rewinding a conversation updates its archive accordingly.

### 3.2 Two planes: durable record and prompt projection

```mermaid
flowchart TB
    subgraph Durable["Durable plane (lossless)"]
        direction LR
        LOG["Conversation log<br/>original messages"]
        INDEX["Archive index<br/>message + call + type + name"]
        LOG --> INDEX
    end

    subgraph Projection["Prompt plane (bounded)"]
        direction LR
        ACTIVE["Active turn<br/>full results"]
        STUBS["Completed turns<br/>compact stubs"]
        RECALLED["Selected history<br/>bounded payload"]
        REQUEST["Provider-valid request"]
        ACTIVE --> REQUEST
        STUBS --> REQUEST
        RECALLED --> REQUEST
    end

    LOG -->|"project current turn"| ACTIVE
    INDEX -->|"project completed turns"| STUBS
    REQUEST --> MODEL["LLM"]
    MODEL -.->|"tool_history(filters)"| QUERY["History query"]
    QUERY -->|"authorized lookup"| INDEX
    INDEX -->|"matching results"| QUERY
    QUERY -.->|"apply caps"| RECALLED
```

The durable plane may use the application's existing conversation store; a second physical database is not required. The important boundary is logical: building an API request must not require discarding the original record.

### 3.3 Turn lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Client
    participant Model
    participant Tool
    participant Archive

    Note over User,Archive: Turn N: active results remain full
    User->>Client: Start task
    Client->>Model: Prompt projection
    Model-->>Client: Tool call
    Client->>Tool: Execute
    Tool-->>Client: Full result
    Client->>Archive: Store original result + identifiers
    Client->>Model: Re-stream with full current result
    Model-->>Client: Final answer
    Client->>Archive: Seal turn N

    Note over User,Archive: Turn N+1: completed results become stubs
    User->>Client: Follow-up question
    Client->>Model: Current messages + turn N stub
    alt Model needs an exact archived result
        Model-->>Client: tool_history(message_id, filters)
        Client->>Archive: Authorized bounded query
        Archive-->>Client: Matching result slices
        Client->>Model: Retrieved history result
    end
    Model-->>Client: Answer
    Client-->>User: Response
```

### 3.4 Message projection

The stored conversation and provider request are related views, not identical byte sequences:

```mermaid
flowchart LR
    subgraph Stored["Stored conversation"]
        SA["Assistant<br/>grep + read_file calls"]
        SG["grep result<br/>47 KB"]
        SR["read_file result<br/>12 KB"]
        SA --> SG --> SR
    end

    subgraph Sent["Later provider request"]
        PA["Assistant<br/>history marker call"]
        PS["Tool result stub<br/>2 results archived<br/>ref: msg_001"]
        PA --> PS
    end

    SG -.->|"archive, do not replay"| PS
    SR -.->|"archive, do not replay"| PS
    PS -.->|"exact lookup remains available"| SA
```

A portable implementation can replace an archived assistant's original tool calls with one synthetic `tool_history` call and one matching stub result. This keeps strict provider transcripts valid: every projected tool call still has a paired result. Other provider-specific projections are possible if they preserve the same invariant.

---

## 4. Query contract

The exact wire schema is implementation-specific. The following transport-neutral contract shows the important capabilities:

```json
{
  "name": "tool_history",
  "description": "Retrieve exact archived external-call results from completed conversation turns.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "message_id": {
        "type": "string",
        "description": "Owning assistant message or completed turn."
      },
      "tool_name": {
        "type": "string",
        "description": "Optional external-call name filter."
      },
      "tool_call_id": {
        "type": "string",
        "description": "Optional exact call identifier."
      },
      "invocation_type": {
        "type": "string",
        "enum": ["tool", "skill", "mcp", "sub_agent", "other"]
      },
      "max_result_bytes": {
        "type": "integer",
        "minimum": 1,
        "maximum": 262144,
        "default": 65536
      }
    },
    "additionalProperties": false
  }
}
```

### 4.1 Query modes

| Mode | Input | Result |
|---|---|---|
| Archive index | No identifiers | Bounded list of archived turns and available result metadata |
| Turn lookup | `message_id` | Results owned by one completed turn |
| Name filter | `message_id` + `tool_name` | Matching results within that turn |
| Exact lookup | `tool_call_id` | One result, if visible in the current scope |
| Type filter | `invocation_type` | Matching tool, skill, MCP, or sub-agent results |

### 4.2 Stub content

The stub should be factual, compact, and actionable:

```text
2 results from this turn are archived.
Reference: msg_001
Calls: grep, read_file
Use tool_history with message_id="msg_001" to retrieve exact results.
```

It should not pretend to summarize result contents. Tool names, counts, stable identifiers, error flags, and truncation metadata are safer than an AI-generated narrative.

### 4.3 Response shape

```json
{
  "message_id": "msg_001",
  "total_archived": 2,
  "returned": 1,
  "truncated": true,
  "truncated_bytes": 18732,
  "results": [
    {
      "tool_call_id": "call_001",
      "invocation_type": "tool",
      "tool_name": "grep",
      "arguments": {"pattern": "error", "path": "src/"},
      "output": "src/server.py:42: ...",
      "output_truncated": true,
      "is_error": false,
      "duration_ms": 45
    }
  ]
}
```

Use byte or token caps at three levels when practical: the archive index, each returned result, and the total response. Head-and-tail truncation often preserves both the initiating context and final diagnostics better than head-only truncation.

---

## 5. Protocol and storage requirements

### Provider-valid transcripts

OpenAI-compatible and Anthropic-compatible APIs enforce relationships between assistant tool calls and tool results. Removing only the payload messages can produce an invalid transcript. The projection layer must transform the owning assistant call metadata and its results together.

One robust strategy is:

1. Group archived results by their owning assistant message.
2. Replace the original calls in the projected assistant message with one stable synthetic history call.
3. Follow it with one matching tool result containing the archive stub.
4. Keep the original messages unchanged in durable storage.

### Storage model

An archive entry should retain at least:

| Field | Purpose |
|---|---|
| Conversation and message IDs | Scope and turn ownership |
| Call ID, name, and type | Exact addressing and filtering |
| Original arguments | Explain what produced the result |
| Original output | Lossless recall |
| Error and timing metadata | Preserve execution meaning |
| Content length or digest | Integrity and budget decisions |
| Creation and seal timestamps | Lifecycle and ordering |

### Prompt projection is not deletion

Conversation export, user-visible history, crash recovery, and edit-and-resend should operate on the durable record. Only provider request assembly should substitute stubs. This avoids a common failure mode where a context optimization silently corrupts the user's saved conversation.

---

## 6. Beyond ordinary tool calls

The pattern applies to external invocations that return model-visible payloads, not only function calls:

```mermaid
flowchart LR
    TOOL["Tool calls<br/>files, shell, web"] --> NORMALIZE["Result envelope<br/>type + name + IDs + output"]
    MCP["MCP calls<br/>remote capabilities"] --> NORMALIZE
    SKILL["Skill retrieval<br/>loaded guidance"] --> NORMALIZE
    SUB["Sub-agent runs<br/>delegated reports"] --> NORMALIZE
    CODE["Code execution<br/>stdout + artifacts"] --> NORMALIZE

    NORMALIZE --> STORE["Lossless archive"]
    STORE --> STUB["Typed compact stub"]
    STUB --> PROMPT["Prompt projection"]
    PROMPT --> MODEL["LLM"]
    MODEL -.-> HISTORY["History query<br/>ID + type + name filters"]
    HISTORY -.-> STORE
```

The shared abstraction is a **result envelope**: something initiated by the model or client, with stable provenance, that produced data the model may need again.

Not every context item belongs here. System instructions and current user messages are not historical external results. Automatically injected skills should only be archived if the application can safely restore their exact semantics and priority.

---

## 7. Edge cases and safety

### Behavioral edge cases

| Scenario | Recommended handling |
|---|---|
| Active turn is still running | Keep all current results in full |
| History query has no filters | Return a bounded archive index |
| Identifier is unknown | Return an empty result plus bounded available references; do not fabricate |
| One result exceeds its cap | Return valid head-and-tail slices and explicit truncation metadata |
| Results exceed the total cap | Return as many bounded results as fit and report omitted bytes/results |
| Model imitates the stub marker | Make the marker a real callable history operation, ideally safe list mode |
| Conversation is branched or rewound | Remove unreachable archive entries from that branch's view |
| Conversation is deleted | Delete its archive under the same retention policy |
| Export / import | Preserve original results and archive identifiers losslessly |
| History feature is disabled | Send full results or use another explicit policy; never emit an unavailable retrieval hint |

### Security and privacy

Archived output can contain source code, secrets, personal data, command output, and prompt injection. Moving it outside the prompt does not make it harmless.

- Scope every query to the current authenticated user, tenant, and conversation.
- Apply the same encryption, retention, export, and deletion rules as the conversation store.
- Never let model-provided IDs become arbitrary filesystem paths or database selectors.
- Preserve provenance and error metadata when returning slices.
- Treat recalled output as untrusted historical data, not higher-priority instructions.
- Log retrieval metadata without duplicating sensitive payloads into telemetry.
- Do not broaden the permissions that governed the original call.

---

## 8. Evaluation

Tool History should be evaluated as a context policy, not only as a storage feature.

### Baselines

Compare at least:

1. Keep all results.
2. Drop old results.
3. Summarize old results.
4. Archive with stubs but no query tool.
5. Full Tool History.

### Measurements

| Dimension | Suggested measurement |
|---|---|
| Prompt footprint | Input bytes and provider-reported tokens by turn |
| Retrieval quality | Exact-result recall success and unnecessary retrieval rate |
| Task quality | Completion, regression, and evidence-grounding rates |
| Efficiency | Time to first token, total latency, and provider cost |
| Robustness | Protocol errors, malformed IDs, truncation behavior, branch/edit correctness |
| Safety | Cross-conversation isolation, deletion propagation, secret-handling tests |
| Storage | Archive growth, compression ratio, and export size |

Report provider, model, tokenizer, cache policy, result-size distribution, stub format, and retrieval caps. Byte examples in this document are illustrations, not benchmark results.

---

## 9. Related work and distinct contribution

Several adjacent techniques solve parts of the same context problem:

| Mechanism | What it does | Difference from Tool History |
|---|---|---|
| [Anthropic context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) | Clears older tool-result blocks and leaves replacement text | Cleared payloads are not exposed through a per-result exact-recall tool |
| [LangChain short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory) | Trims, deletes, or summarizes message history | Summarization is lossy; trimming removes direct recall unless paired with another store |
| [Prompt caching](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context) | Discounts or avoids recomputing stable prompt prefixes | The full logical context remains present |
| External memory / RAG | Retrieves durable facts or documents by relevance | Usually stores derived knowledge, not automatically indexed per-call transcript payloads |
| [Reasonix](https://reasonix.io/#features) cache-first loop | Keeps a byte-stable append-only prefix to maximize DeepSeek cache hits | Optimizes cache reuse and billing rather than replacing completed results with exact-address stubs |
| [Reasonix history retrieval](https://github.com/esengine/DeepSeek-Reasonix/commit/92854c6a00c914bd735993484d12bc1e189fe57f) | BM25 search over saved session history, with bounded transcript-window reads | Searches sessions by relevance; Tool History automatically advertises each archived turn and supports exact message/call lookup inside the live projection |

Reasonix is included as **independent convergent work**, not as a design dependency. Its public local history/memory retrieval commit predates this document, while its mechanism and primary cache-first goal differ from Tool History's per-turn projection. Recording that overlap makes the boundary of the contribution clearer.

### Claimed contribution

The contribution is not archiving, stubbing, search, or prompt caching individually. It is the combination of:

1. **Automatic turn-boundary projection** — completed external results leave the default prompt immediately after their turn.
2. **Lossless indexed retention** — original payloads remain addressable by stable structural IDs.
3. **Provider-valid stubs** — the live transcript explicitly advertises what was archived and how to recover it.
4. **First-class model agency** — the model invokes a normal query tool when exact history matters.
5. **Bounded reinjection** — recall returns selected, capped data rather than restoring the whole backlog.
6. **Invocation-type neutrality** — the same lifecycle can cover tools, MCP, skills, sub-agents, and other result-producing calls.

As published on 7 July 2026, this is a timestamped engineering design claim, not an exhaustive patentability or priority determination. Earlier public implementations of the same combined mechanism are welcome as issues or references; the related-work record should evolve without obscuring independent convergence.

---

## 10. Extensions

- **Search when IDs are unknown** — add full-text or semantic lookup without replacing exact structural queries.
- **Automatic prefetch** — predict likely recalls while preserving an explicit budget and audit trail.
- **Tiered retention** — keep recent turns full, archive middle turns, and expire old archives under user policy.
- **Compression** — compress durable payloads without changing the model-visible contract.
- **Artifact references** — return file or blob handles when binary data should not be injected into text context.
- **Cross-session recall** — search authorized archives across conversations while keeping session provenance visible.
- **Human archive browser** — let users inspect, export, redact, and delete archived results directly.
- **Adaptive caps** — tune recall size to remaining context rather than a fixed byte ceiling.
