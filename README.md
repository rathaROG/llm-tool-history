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

# Tool History — Lazy-Loaded Context Management for LLM External Calls

- **Date:** 2026-07-07
- **Author:** Ratha SIV

---

## Abstract

Every LLM client that supports external invocations — tool calls, skills,
MCP servers, sub-agents — faces the same problem: results accumulate in
the conversation context, growing without bound. The standard approaches —
keep everything (bloated), drop everything (amnesiac), or summarize (lossy)
— all have trade-offs.

**Tool History** is a fourth approach: archive full results after each
completed turn, replace them with compact stubs, and give the model a query
tool to retrieve archived results on demand. Context stays lean, but nothing
is lost — the model decides when to pull history, just like it decides when
to read a file or call a tool in the first place.

---

## 1. The Problem

### 1.1 Tool Calling 101

Modern LLMs (OpenAI, Anthropic, DeepSeek, local models) can call external
tools. The flow:

```mermaid
sequenceDiagram
    actor User
    participant LLM
    participant Tools

    User->>LLM: "What files mention 'error'?"
    LLM->>Tools: grep("error", "src/")
    Tools-->>LLM: 47 KB of matches
    LLM->>Tools: read_file("server.py", 100, 120)
    Tools-->>LLM: 2 KB of code
    LLM-->>User: "Found in server.py, config.py, utils.py"
```

The tool results (47 KB + 2 KB) are stored in the conversation history as
assistant/tool message pairs. This is the **tool log.**

### 1.2 The Accumulation Problem

Every subsequent request includes ALL previous tool results:

```mermaid
flowchart LR
    subgraph Turn1["Turn 1"]
        U1["👤 User"] --> A1["🤖 Assistant"]
        A1 -->|"tool_calls"| T1["🔧 grep"]
        T1 --> R1["📋 47 KB"]
        R1 --> A1b["🤖 Final answer"]
    end
    subgraph Turn2["Turn 2"]
        U2["👤 User"] --> A2["🤖 Assistant"]
        A2 -->|"tool_calls"| T2["🔧 read_file"]
        T2 --> R2["📋 15 KB"]
        R2 --> A2b["🤖 Final answer"]
    end
    subgraph Turn3["Turn 3"]
        U3["👤 User"] --> A3["🤖 Assistant"]
    end

    Turn1 --> Turn2 --> Turn3
    R1 -.->|"47 KB included again"| A3
    R2 -.->|"15 KB included again"| A3

    style R1 fill:#f96,stroke:#900
    style R2 fill:#f96,stroke:#900
```

After 5 turns with 10 tool calls each at ~30 KB per result:

| Turn | Context size (tool results only) |
|---|---|
| 1 | 300 KB |
| 2 | 600 KB |
| 3 | 900 KB |
| 5 | 1,500 KB |

This grows linearly with every turn. The model re-processes stale grep output
from turn 1 on every request in turn 5.

### 1.3 Why This Matters

| Problem | Mechanism |
|---|---|
| **Context exhaustion** | Tool logs push conversation history and instructions out of the context window |
| **Lost-in-the-middle** | Models attend poorly to information buried deep in long contexts — old tool results become noise |
| **Hallucination** | The model latches onto irrelevant strings in stale logs instead of the actual conversation |
| **Cost** | Paid APIs charge per token — re-transmitting 1.5 MB of dead data per request is pure waste |
| **Latency** | Larger prompts = slower generation, especially with local models |

---

## 2. Existing Approaches

```mermaid
flowchart TB
    subgraph A["Approach A: Keep Everything"]
        A1["Store full tool results forever"]
        A2["Re-send in every request"]
        A1 --> A2
    end
    subgraph B["Approach B: Drop Everything"]
        B1["Strip tool results after turn N"]
        B2["Model forgets what it did"]
        B1 --> B2
    end
    subgraph C["Approach C: Summarize"]
        C1["Ask the model to summarize old results"]
        C2["Replace logs with summary"]
        C1 --> C2
    end

    A --> A3["✅ Lossless<br/>❌ Bloat"]
    B --> B3["✅ Lean<br/>❌ Amnesia"]
    C --> C3["⚠️ Compact<br/>⚠️ Lossy"]
```

| Approach | Examples | Strengths | Weaknesses |
|---|---|---|---|
| **Keep Everything** | Most open-source clients, early ChatGPT | Lossless, simple | Context bloat, cost, hallucinations |
| **Drop Everything** | ChatGPT (sliding window) | Lean context | Model forgets past work, re-reads files |
| **Summarize** | Claude Code, Cursor | Compact | Lossy — summaries omit details the model later needs |

---

## 3. Approach D: Tool History (Lazy-Loaded Archive)

### 3.1 Idea

```
┌──────────────────────────────────────────────────────────┐
│                    CONTEXT SPLIT                         │
│                                                          │
│  # ACTIVE TURN                                           │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Current user → assistant cycle                     │ │
│  │  All tool results included in full                  │ │
│  │  Model needs them for real-time reasoning           │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                          │
│  # ARCHIVED TURNS                                        │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  All previous cycles                                │ │
│  │  Assistant messages: keep tool_calls metadata       │ │
│  │  Tool results:       replaced with stubs            │ │
│  │  Archive tool:       queryable by the model         │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

Rather than keeping or dropping — **archive and index.**

1. During an active turn, the model sees full tool results (it needs them
   mid-reasoning).
2. When a turn completes, tool results are archived — stored in full but
   removed from the live context.
3. A compact **stub** replaces them: `"3 tool results archived. Use
   tool_history(message_id="msg_42") to retrieve."`
4. The model can call `tool_history` to query the archive — by message,
   by tool name, or by specific call ID.
5. Results come back with configurable caps (per-result and total) to
   prevent re-bloating the context.

### 3.2 Architecture

```mermaid
flowchart TB
    subgraph Archive["Archive Store (lossless)"]
        FULL["Full tool results<br/>keyed by message_id + tool_call_id"]
    end

    subgraph Context["Context Builder"]
        MSG["Build messages for API request"]
        DETECT{"Active turn?"}
        STUBS["Generate stubs"]
        ACTIVE["Include full results"]
    end

    subgraph Model["LLM"]
        REQ["Receives context"]
        DECIDE{"Needs old results?"}
    end

    subgraph Query["tool_history Tool"]
        LOOKUP["Query archive by<br/>message_id / tool_name / call_id"]
        CAP["Apply size caps<br/>(per-result + total)"]
    end

    MSG --> DETECT
    DETECT -->|"yes"| ACTIVE --> REQ
    DETECT -->|"no"| STUBS --> REQ
    REQ --> DECIDE
    DECIDE -->|"yes"| LOOKUP
    LOOKUP --> Archive
    Archive --> CAP
    CAP --> REQ
```

### 3.3 Message Transformation

```mermaid
flowchart LR
    subgraph Before["Before: Full Logs Forever"]
        direction TB
        B_U1["👤 Turn 1 user"] --> B_A1["🤖 Turn 1 assistant<br/>tool_calls: [grep, read_file]"]
        B_A1 --> B_T1["📋 grep result: 47 KB<br/>found 27 matches..."]
        B_T1 --> B_T2["📋 read_file result: 12 KB<br/>// Error handling middleware..."]
        B_T2 --> B_U2["👤 Turn 2 user"] --> B_A2["🤖 Turn 2 assistant<br/>⚠️ context: 59 KB of old logs"]
    end

    subgraph After["After: Stubs + tool_history"]
        direction TB
        A_U1["👤 Turn 1 user"] --> A_A1["🤖 Turn 1 assistant<br/>tool_calls: [grep, read_file]<br/>message_id: msg_001"]
        A_A1 --> A_STUB["⚠️ 2 tool results archived.<br/>Use tool_history(message_id=msg_001)<br/>Tools: grep, read_file"]
        A_STUB --> A_U2["👤 Turn 2 user"] --> A_A2["🤖 Turn 2 assistant<br/>✅ context: ~200 bytes of stubs"]
    end

    Before -.-> After
    style B_T1 fill:#f96,stroke:#900
    style B_T2 fill:#f96,stroke:#900
    style A_STUB fill:#9f9,stroke:#090
```

### 3.4 Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Archive
    participant LLM

    rect rgb(255, 245, 230)
    Note over User,LLM: Turn 1 — Active (full results)
    User->>Client: "Search for error handling in src/"
    Client->>LLM: request(messages, tools)
    LLM-->>Client: tool_call: grep("error", "src/")
    Client->>Client: execute grep → 47 KB
    Client->>Archive: store(turn=1, call=grep, result=47KB)
    Client->>LLM: re-stream (includes 47 KB result)
    LLM-->>Client: tool_call: read_file("server.py")
    Client->>Client: execute read_file → 12 KB
    Client->>Archive: store(turn=1, call=read_file, result=12KB)
    Client->>LLM: re-stream (includes both results)
    LLM-->>Client: "Found in server.py, config.py..."
    Client->>Archive: seal(turn=1) ← archive now active
    end

    rect rgb(230, 245, 255)
    Note over User,LLM: Turn 2 — Archived (stubs only)
    User->>Client: "What files were modified?"
    Client->>LLM: request(stubs: "2 results archived...<br/>use tool_history(message_id='msg_1')")
    LLM-->>Client: tool_call: tool_history(message_id="msg_1")
    Client->>Archive: query(message_id="msg_1")
    Archive-->>Client: grep: 47 KB, read_file: 12 KB
    Client->>LLM: re-stream (includes retrieved results)
    LLM-->>Client: "You searched for error handling across src/<br/>and found references in 3 files..."
    end
```

---

## 4. The Query Tool

### 4.1 Tool Definition

```json
{
  "name": "tool_history",
  "description": "Retrieve archived tool call results from previous conversation turns. Tool results from completed turns are archived and replaced with stubs by default. Use this tool to pull back specific results when you need to reference past tool output.",
  "parameters": {
    "type": "object",
    "properties": {
      "message_id": {
        "type": "string",
        "description": "The id of the assistant message whose tool results to retrieve."
      },
      "tool_name": {
        "type": "string",
        "description": "Filter to a specific tool: 'grep', 'read_file', 'run_shell', etc."
      },
      "tool_call_id": {
        "type": "string",
        "description": "A specific tool call id to retrieve exactly one result."
      },
      "max_result_bytes": {
        "type": "integer",
        "default": 65536,
        "description": "Maximum total bytes across all returned results (1–262144). Individual results are capped at 32768 bytes head+tail."
      }
    }
  }
}
```

### 4.2 Stub Format

When `tool_history` is available, each archived turn's tool results are
replaced with a single synthetic tool message in context:

```
role: tool
tool_call_id: __archived__
content:
  ⚠️ 3 tool results from this turn have been archived.
  Use tool_history with message_id="msg_abc123" to retrieve them.
  Tools called: grep, read_file, run_shell.
```

The assistant message retains its `tool_calls` metadata — call IDs, tool
names, arguments, timestamps — so the model knows exactly *what* happened
and has the message ID to query the archive.

### 4.3 Response Format

```json
{
  "message_id": "msg_abc123",
  "total_archived": 5,
  "returned": 3,
  "truncated": true,
  "truncated_bytes": 48000,
  "results": [
    {
      "tool_call_id": "call_001",
      "tool_name": "grep",
      "arguments": {"searches": [{"pattern": "error", "path": "src/"}]},
      "output": "src/server.py:42: // Error handler...\nsrc/config.py:15: ...",
      "output_truncated": false,
      "is_error": false,
      "duration_ms": 45
    }
  ]
}
```

### 4.4 Query Modes

| Mode | Parameters | Returns |
|---|---|---|
| **List turns** | (none) | Summary of all archived turns: `[{message_id, tool_count, tools: ["grep","read_file"]}]` |
| **Turn lookup** | `message_id` | All results for that turn |
| **Filtered** | `message_id` + `tool_name` | Results matching the tool within that turn |
| **Specific** | `tool_call_id` | Exactly one result |

---

## 5. Comparison

```mermaid
flowchart LR
    subgraph Keep["Keep Everything"]
        K1["Turn 1: 300 KB"] --> K2["Turn 2: 600 KB"]
        K2 --> K3["Turn 3: 900 KB"]
        K3 --> K5["Turn 5: 1,500 KB"]
    end

    subgraph Drop["Drop Everything"]
        D1["Turn 1: 300 KB"] --> D2["Turn 2: 300 KB"]
        D2 --> D3["Turn 3: 300 KB"]
        D3 --> D5["Turn 5: 300 KB — but forgot Turn 1"]
    end

    subgraph History["Tool History"]
        H1["Turn 1: 300 KB"] --> H2["Turn 2: 200 B stubs + 300 KB active"]
        H2 --> H3["Turn 3: 200 B stubs + 300 KB active"]
        H3 --> H5["Turn 5: 200 B stubs + 300 KB active<br/>✅ queryable archive of all past results"]
    end

    style K5 fill:#f96,stroke:#900
    style D5 fill:#ff9,stroke:#990
    style H5 fill:#9f9,stroke:#090
```

| | Keep Everything | Drop Everything | Summarize | **Tool History** |
|---|---|---|---|---|
| Context size (turn 10) | ~3 MB | ~300 KB | ~100 KB | ~300 KB |
| Lossless | ✅ | ❌ | ❌ | ✅ |
| Past results reachable | ✅ (always in context) | ❌ | ⚠️ (via summary) | ✅ (on demand) |
| Hallucination risk | High | Medium | Medium | Low |
| Implementation complexity | Trivial | Simple | Medium | Medium |

---

## 6. Edge Cases

| Scenario | Handling |
|---|---|
| **Active turn in progress** | Full results stay in context — the model needs them for reasoning |
| **Model calls tool_history for non-existent message_id** | Return `{ results: [], total_archived: 0, error: "message_id not found" }` |
| **Single result exceeds per-result cap** | Truncate to 32 KB head+tail, set `output_truncated: true` |
| **All results exceed total cap** | Return as many as fit, set `truncated: true` with `truncated_bytes` |
| **Retry / edit-and-resend** | Messages below the edited point are dropped — no archived results remain for that portion |
| **Model forgets to call tool_history** | Stubs contain enough metadata for the model to answer "I searched for X and found Y" without re-querying |
| **Nested tool calls** | Sub-agent tool calls are archived with their parent turn — querying the parent message returns all nested results |
| **Skills and MCP servers** | Same archival pattern — see §6.1 |

---

### 6.1 Skills, MCP, and Other External Calls

The `tool_history` pattern applies to any external call that produces a
result — not just tool calls. The unifying concept is an **external
invocation:** something the model initiates that returns data.

```mermaid
flowchart LR
    subgraph Sources["External Invocations"]
        TC["🔧 Tool Calls<br/>grep, read_file, run_shell"]
        SK["📚 Skills<br/>domain knowledge, specialized prompts"]
        MC["🔌 MCP Servers<br/>filesystem, database, APIs"]
        SA["🤖 Sub-Agents<br/>delegated tasks, research"]
        OT["📡 Other<br/>web search, code execution"]
    end

    subgraph Archive["Archive Store"]
        IDX["Indexed by<br/>message_id + invocation_type + name"]
    end

    subgraph Query["tool_history Query"]
        Q["Filter by:<br/>message_id, name, type, call_id"]
    end

    TC --> Archive
    SK --> Archive
    MC --> Archive
    SA --> Archive
    OT --> Archive
    Archive --> Q
```

Each invocation type has the same lifecycle:

| Phase | Tool Call | Skill | MCP Server |
|---|---|---|---|
| **Invoke** | Model calls `grep(...)` | System injects skill prompt | Model calls `mcp__fs__read(...)` |
| **Execute** | Client runs grep | LLM generates with skill context | MCP server processes request |
| **Result** | 47 KB matches | Generated text | File contents, DB rows, etc. |
| **Archive** | Stored, replaced with stub | Stored, replaced with stub | Stored, replaced with stub |
| **Retrieve** | `tool_history(message_id="...")` | Same query tool | Same query tool |

The stub format adapts trivially:

```
⚠️ 4 external results from this turn have been archived.
Use tool_history with message_id="msg_abc123" to retrieve them.

  Tool calls:   grep, read_file
  Skills:       security-review
  MCP servers:  filesystem (read_file, list_dir)
```

The `tool_history` response includes a `type` field:

```json
{
  "results": [
    { "type": "tool_call", "tool_call_id": "...", "name": "grep", ... },
    { "type": "skill", "name": "security-review", "output": "...", ... },
    { "type": "mcp", "server": "filesystem", "name": "read_file", ... }
  ]
}
```

The query tool gains one optional filter:

```json
{
  "type": "tool_call | skill | mcp | sub_agent"
}
```

Everything else — caps, truncation, edge cases — is identical. The archive
doesn't care what produced the result; it only cares that it was produced
and might be needed later.

---

## 7. Extension Ideas

- **Auto-prefetch:** System prompt hints the model to call `tool_history` at the start of each turn with the previous turn's message_id
- **Time-based expiry:** Archive results older than N turns (keep last 3 turns full, archive the rest)
- **Full-text search:** `tool_history(query="authentication", max_results=5)` for when the model doesn't know which turn had the relevant output
- **Compression:** Archive store compresses large results (base64, gzip) transparently
- **Cross-session persistence:** Archive survives app restart via IndexedDB or filesystem

---

## 8. Prior Art and Novelty

Existing context management strategies for LLM external calls fall into three
categories (see §2). Tool History is distinct in combining:

1. **Structural preservation** — the assistant/external-result message structure is kept intact (metadata, arguments, timestamps), unlike summarization which discards it
2. **Lazy loading** — the model pulls history on demand via a first-class tool, unlike sliding windows which silently drop context
3. **Lossless archival** — full results are always reachable, unlike summarization which permanently loses detail
4. **Model agency** — the model decides when and what to retrieve, unlike fixed policies (keep N turns, drop everything after)
5. **Invocation-type agnostic** — works identically for tool calls, skills, MCP servers, and sub-agents — any external call with a result

No known LLM client or framework implements this pattern as of July 2026.

---

[![LICENSE](https://img.shields.io/badge/LICENSE-Apache_2.0-blue)](LICENSE)
