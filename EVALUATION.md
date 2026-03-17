# GitNexus System Evaluation

**Date:** 2026-03-17
**Version:** 1.4.0

---

## 1. Overview

GitNexus is a graph-powered code intelligence platform that indexes source code into a knowledge graph and exposes it via MCP (Model Context Protocol), CLI, and Web UI. It targets AI agents — giving them structural understanding of codebases beyond what grep/IDE search provides.

**Architecture:** Monorepo with 4 packages:
- `gitnexus/` — Core CLI + MCP server (Node.js/TypeScript)
- `gitnexus-web/` — Web UI (React + Vite + Sigma.js)
- `gitnexus-claude-plugin/` — Claude Code integration
- `gitnexus-cursor-integration/` — Cursor editor integration

---

## 2. Basic System Flows

### Flow 1: Indexing Pipeline (`gitnexus analyze`)

The core flow. Transforms raw source code into a queryable knowledge graph via 8 sequential phases:

```
Repository
    |
    v
[Phase 1: Extract] — Scan filesystem, respect .gitignore/.gitnexusignore
    |
    v
[Phase 2: Structure] — Build folder/file hierarchy nodes
    |
    v
[Phase 3: Parse] — Tree-sitter AST extraction (chunked at 20MB, worker pool)
    |
    v
[Phase 4: Imports] — Cross-file import resolution (suffix index, language-specific resolvers)
    |
    v
[Phase 5: Calls] — Function call tracing with confidence scoring + constructor binding
    |
    v
[Phase 6: Heritage] — Class inheritance, interface implementation, MRO computation
    |
    v
[Phase 7: Communities] — Leiden clustering on CALLS graph → functional areas
    |
    v
[Phase 8: Processes] — Entry point detection → BFS trace → execution flow chains
    |
    v
.gitnexus/ (LadybugDB index)
```

**Key design decisions:**
- Chunked parsing (20MB budget) keeps memory under control for large repos
- Phases 4-6 (imports/calls/heritage) run in parallel per chunk via `Promise.all`
- Worker pool for parsing with sequential fallback
- Supports 11+ languages via tree-sitter native bindings

---

### Flow 2: MCP Server (`gitnexus mcp`)

AI agents interact with the knowledge graph via stdio MCP protocol:

```
AI Agent (Claude/Cursor)
    |  stdin/stdout (MCP protocol)
    v
[MCP Server] — @modelcontextprotocol/sdk
    |
    v
[LocalBackend] — Multi-repo manager, lazy LadybugDB connections
    |
    +---> [query]           — Hybrid search (BM25 + semantic + RRF) → process-grouped results
    +---> [context]         — 360-degree symbol view (callers, callees, process participation)
    +---> [impact]          — Blast radius analysis (d=1 WILL BREAK, d=2 LIKELY, d=3 MAY)
    +---> [detect_changes]  — Git diff → affected symbols & processes
    +---> [rename]          — Graph-aware multi-file rename (dry_run supported)
    +---> [cypher]          — Raw Cypher queries (read-only enforced)
    +---> [list_repos]      — Discover indexed repositories
    |
    v
[Resources] — gitnexus://repo/{name}/context, /clusters, /processes, /process/{name}
```

**Key design decisions:**
- Next-step hints appended to every tool response guide agents to logical follow-up actions
- Cypher write operations are blocked (`CREATE`, `DELETE`, `SET`, etc.)
- Lazy DB connections with 5-minute idle timeout
- Multi-repo support via global registry (`~/.gitnexus/registry.json`)

---

### Flow 3: Query & Search Pipeline

```
User query (natural language or keyword)
    |
    v
[BM25 Search] — Full-text index on symbol names, file paths, content
    |
    v (parallel)
[Semantic Search] — HuggingFace embeddings (optional, if index has embeddings)
    |
    v
[Reciprocal Rank Fusion (RRF)] — Merge rankings (k=60)
    |
    v
[Process Grouping] — Map results to execution flows
    |
    v
Response: { processes (ranked), process_symbols, definitions }
```

---

### Flow 4: Process Detection (Execution Flow Discovery)

```
Knowledge Graph (post-parse)
    |
    v
[Find Entry Points] — Functions with no/few internal callers, scored by heuristics
    |
    v
[BFS Trace Forward] — Follow CALLS edges (max depth=10, max branching=4)
    |
    v
[Deduplication] — Group similar paths, remove subsets
    |
    v
[Labeling] — Heuristic names from entry/terminal symbols + community membership
    |
    v
Process nodes + STEP_IN_PROCESS edges (max 75 processes, min 3 steps each)
```

**Process types:** `intra_community` (within one functional area) and `cross_community` (spanning multiple areas).

---

### Flow 5: Community Detection (Functional Area Clustering)

```
Knowledge Graph (CALLS edges only)
    |
    v
[Build Graphology graph] — Functions/Methods/Classes as nodes, CALLS as edges
    |
    v
[Leiden Algorithm] — Community detection with modularity optimization
    |
    v
[Heuristic Labeling] — Name each community from dominant file paths/symbols
    |
    v
Community nodes + MEMBER_OF edges
```

---

### Flow 6: Impact Analysis

```
Target symbol
    |
    v
[Cypher traversal] — Follow edges upstream (callers) or downstream (callees)
    |
    v
[Depth classification]
    d=1: WILL BREAK    — Direct callers/importers → MUST update
    d=2: LIKELY AFFECTED — Indirect dependencies → Should test
    d=3: MAY NEED TESTING — Transitive → Test if critical path
    |
    v
[Process mapping] — Which execution flows are affected
    |
    v
Response: { affected symbols by depth, affected processes, risk level }
```

---

### Flow 7: Web UI Flow

```
User (browser)
    |
    v
[Drag & Drop ZIP] or [Connect to local CLI server]
    |
    v
[Client-side indexing] — Tree-sitter WASM + LadybugDB WASM + Web Workers
    |
    v
[Graph Visualization] — Sigma.js (WebGL) + force-directed layout
    |
    v
[AI Chat] — LangChain integration (OpenAI, Anthropic, Ollama, Google)
```

---

## 3. Strengths

1. **Multi-phase pipeline with memory management** — 20MB chunk budget prevents OOM on large repos; worker pool parallelizes parsing
2. **Process detection** is the differentiator — maps "how features work" as execution flows, not just symbol search
3. **Hybrid search (BM25 + semantic + RRF)** — production-grade approach used by Elasticsearch/Pinecone
4. **Next-step hints** in MCP responses — self-guiding workflow for AI agents
5. **Language breadth** — 11+ languages via tree-sitter
6. **Safety** — Cypher write blocking, dry_run for renames, impact risk levels

## 4. Potential Concerns

1. **Sequential phase dependency** — Phases 1-8 must run in order; if community detection is slow, processes wait
2. **Process detection limits** — max 75 processes, max depth 10 — could miss long chains in large monorepos
3. **Cross-chunk resolution accuracy** — documented ~5% loss when symbols span chunks
4. **LadybugDB maturity** — relatively new embedded DB (v0.15), recently migrated from KuzuDB
5. **Embedding dependency** — HuggingFace transformers.js adds significant startup cost; optional but needed for semantic search
6. **No incremental indexing** — full re-analyze required after code changes (mitigated by auto-hook after commits)

## 5. Summary

GitNexus is a well-architected code intelligence system with clear separation of concerns. Its core value proposition — execution flow detection and process-grouped search — goes beyond traditional code search. The 8-phase pipeline is robust with practical memory management. The MCP interface is thoughtfully designed with self-guiding hints. Main areas for improvement are incremental indexing and scaling limits for very large monorepos.
