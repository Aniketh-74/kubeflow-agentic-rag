# Agentic RAG on Kubeflow — GSoC 2026 Proposal & Contributions

**A multi-agent RAG reference architecture for `kubeflow/docs-agent`, designed Kubeflow-native: KFP pipelines feeding Milvus, KServe-served inference, Kagent-orchestrated routing.**

> **Status & honesty note:** This was my Google Summer of Code 2026 proposal for Kubeflow (CNCF). It was **not selected**. The design work, the upstream PRs, and the community engagement were real — and the core ideas (multi-source retrieval, intent routing, eval-first RAG, MCP for IDE integration) are ones I'm now building independently in RepoAtlas. This repo preserves the proposal as a design artifact, pinned to the repo state of March–April 2026 (the project has evolved since).

![Kubeflow](https://img.shields.io/badge/Kubeflow-CNCF-326CE5) ![KFP](https://img.shields.io/badge/Kubeflow-Pipelines-blue) ![KServe](https://img.shields.io/badge/KServe-vLLM-green) ![Milvus](https://img.shields.io/badge/Milvus-vector_DB-00A1EA)

---

## Upstream contributions (the shipped part)

| Contribution                                                              | What it does                                                                                                                                                                                                                                                                                                                                                                 | Status                |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| [PR #173](https://github.com/kubeflow/docs-agent/pull/173)                | **30-case unit test suite** for `server/app.py` (addresses [#44](https://github.com/kubeflow/docs-agent/issues/44)): MilvusSearchClient (lazy init, connection reuse, encoder caching, error recovery), `execute_tool`, health checks, TOOLS config, SYSTEM_PROMPT validation, message parsing, env config — fully mocked via `unittest.mock`, no Milvus/KServe/LLM required | Under review          |
| [PR #159](https://github.com/kubeflow/docs-agent/pull/159)                | **Milvus connection pooling** (singleton pattern) across `server/app.py` and `server-https/app.py` (addresses [#28](https://github.com/kubeflow/docs-agent/issues/28)) — eliminates per-request embedding-model load (~2–5s) and TCP connect overhead (~50–100ms)                                                                                                            | CONFIRM: under review |
| [Design discussion #59](https://github.com/kubeflow/docs-agent/issues/59) | Review comments on the mentors' agentic RAG design; active in `#kubeflow-doc-agent` (CNCF Slack) since March 2026                                                                                                                                                                                                                                                            | Ongoing               |

## The problem (baseline, March 2026)

`docs-agent` was a WebSocket server doing semantic search against a **single** Milvus collection through **one** tool (`search_kubeflow_docs`), streaming Llama 3.1 responses via KServe. Two KFP pipelines existed (website scrape → chunk → embed with `all-mpnet-base-v2` → COSINE/IVF_FLAT index; GitHub issues fetch).

**Gaps identified:** no routing across docs/code/issues · no code ingestion from `kubeflow/manifests` · no evaluation framework or golden dataset · flat, low-granularity citations · minimal MCP support for IDEs · zero server test coverage.

## Proposed architecture (3 phases, ~350 hrs)

### Phase 1 — Ingestion & foundation

Three dedicated KFP pipelines feeding **separate Milvus collections**:

| Collection   | Source             | Metadata                     | Use case              |
| ------------ | ------------------ | ---------------------------- | --------------------- |
| `docs_rag`   | kubeflow/website   | component, version, doc_type | Conceptual questions  |
| `code_rag`   | kubeflow/manifests | repo, language, file_type    | Config & code lookups |
| `issues_rag` | GitHub issues      | repo, state, labels          | Troubleshooting       |

### Phase 2 — Core agent & routing

Replace the single tool with an **intent-classification layer** routing to three specialized tools (`search_docs`, `search_code`, `search_issues`) — implemented as a **Kagent CRD** (primary), with LangGraph documented as the alternative.

### Phase 3 — Quality & reach

**MCP server expansion** for direct IDE integration (Cursor, Claude, Copilot) · **RAGAS-based evaluation** · **Golden Dataset** for continuous regression benchmarking.

```mermaid
flowchart LR
    U[User / IDE via MCP] --> IC[Intent classifier<br/>Kagent CRD]
    IC --> D[search_docs] --> M1[(docs_rag)]
    IC --> C[search_code] --> M2[(code_rag)]
    IC --> I[search_issues] --> M3[(issues_rag)]
    D & C & I --> LLM[KServe · Llama 3.1 · vLLM]
    LLM --> R[Cited answer]
    EV[RAGAS + Golden Dataset] -.evaluates.-> R
```

## Why "dogfooded" mattered

The design uses Kubeflow to serve Kubeflow: KFP runs the ingestion, KServe serves the model, Kagent orchestrates the agent — a reference architecture the community could point at when someone asks "how do I build agentic RAG on Kubeflow?"

## What happened next

Not selected — the ideas didn't stop. The eval-first retrieval design, the multi-source routing, and the MCP-for-IDEs thread continue in **[RepoAtlas](CONFIRM-REPO-LINK)**, my GraphRAG codebase-onboarding agent with a live flat-RAG-vs-GraphRAG ablation.

---

_Proposal author: Aniketh Mahadik · [LinkedIn](https://linkedin.com/in/aniketh-mahadik) · Mentors on the Kubeflow side: @chasecadet, @tarekabouzeid_
