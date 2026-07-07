# GSoC 2026 Proposal

## Agentic RAG on Kubeflow
### Evolving kubeflow/docs-agent into a Multi-Agent Retrieval-Augmented Generation Reference Architecture for the Kubeflow Community

**Aniketh Mahadik**
Product Engineer 2, Dell Technologies, Bengaluru, India
anikethani32@gmail.com | github.com/Aniketh-74 | linkedin.com/in/aniketh-mahadik

**Mentors:** @chasecadet, @tarekabouzeid | **Project Size:** Large (~350 hrs) | **Timezone:** IST (UTC+5:30)

---

## Abstract

I propose to evolve kubeflow/docs-agent from its current single-tool retrieval system into an enterprise-grade multi-agent RAG reference architecture native to Kubeflow. The project delivers three core components: (1) reusable KFP ingestion pipelines that index documentation, source code, and GitHub issues into separate Milvus collections with metadata tagging, (2) an agentic routing layer using Kagent/LangGraph that classifies user intent and routes queries to specialized search tools, and (3) a thin-context MCP server enabling direct IDE integration for developers using Cursor, Claude, or Copilot. I have already contributed PR #159 (Milvus connection pooling) and a comprehensive unit test suite to the docs-agent repo. The result is a dogfooded system — Kubeflow using Kubeflow to serve its own community.

---

## 1. Current State of docs-agent

I have reviewed the entire docs-agent codebase (~1,500 lines across three core Python files) and the 195-line project specification (`gsoc2026_agentic_rag.md`). The system today is a WebSocket server that accepts user queries via `server/app.py`, performs semantic search against a Milvus vector database using a single tool (`search_kubeflow_docs`), and streams responses from Llama 3.1 served via KServe. A pair of KFP pipelines handle ingestion: one scrapes the Kubeflow website from GitHub, chunks with RecursiveCharacterTextSplitter (1000 chars, 100 overlap), embeds with all-mpnet-base-v2 (768 dims), and stores in Milvus with COSINE/IVF_FLAT indexing. The other fetches GitHub issues with comments.

There is also a 64-line MCP server skeleton under `kagent-feast-mcp/` using FastMCP, and Kubernetes manifests for Milvus (StatefulSet), KServe InferenceService, and a vLLM serving runtime. The project spec describes three architectural blueprints (A: Custom KServe, B: Kagent [primary], C: LangGraph/ADK) across four decoupled layers.

### 1.1 Gaps Identified in the Current Codebase

- **Single tool:** The LLM has only `search_kubeflow_docs` — no ability to route between docs, code, and issues
- **No code ingestion:** Release code from `kubeflow/manifests` is not indexed at all
- **No evaluation:** No way to measure retrieval quality, answer accuracy, or regression
- **Flat citations:** Returns a URL but no section-level or file-path granularity
- **No MCP for IDEs:** Developers cannot query the knowledge base from Cursor/Claude/Copilot
- **Connection overhead:** Creates new TCP + model load per request (I fixed this in PR #159)
- **No Golden Data:** No curated benchmark of verified Q&A pairs for continuous testing
- **Zero tests:** No unit or integration test suite for the server application

---

## 2. Proposed Approach

My approach follows the three-phase structure from the project spec and centers on Architecture B (Kagent) as the primary deployment target, with Architecture C (LangGraph) as a documented alternative. I have scoped each phase for roughly 4 weeks within the 350-hour budget, with explicit deliverables per week.

### 2.1 Phase 1: Ingestion and Foundation (Weeks 1–4)

Three KFP ingestion pipelines, each feeding a dedicated Milvus collection:

**Documentation pipeline** — Extend `kubeflow-pipeline.py` with semantic chunking. Instead of splitting at arbitrary character boundaries, split on document structure (Markdown headings, code fences, section breaks) using LangChain's `MarkdownHeaderTextSplitter`. Each chunk gets metadata: component (KFP, KServe, Katib, Notebooks), version, document type (tutorial, API ref, troubleshooting guide). This metadata is critical for intelligent routing in Phase 2.

**Code pipeline (new)** — A new KFP pipeline that processes `kubeflow/manifests`. For YAML: extract CRD definitions, Helm values, Kustomize overlays, and deployment configs. For Python: use the `ast` module to parse function signatures, class hierarchies, and docstrings. Chunk code with context-aware overlap so function boundaries are preserved. Store in `code_rag` collection with fields for repo, language, and component.

**Issues pipeline** — Route existing `download_github_issues()` output into a dedicated `issues_rag` collection. Add metadata for repo, issue number, state (open/closed), labels, and creation date. This enables the agent to route troubleshooting queries to real community discussions.

| Collection | Source | Key Metadata | Use Case |
|---|---|---|---|
| `docs_rag` | kubeflow/website | component, version, doc_type | Conceptual questions |
| `code_rag` | kubeflow/manifests | repo, language, file_type | Config & code lookups |
| `issues_rag` | GitHub issues | repo, state, labels | Troubleshooting |

### 2.2 Phase 2: Core Agent and Routing (Weeks 5–8)

With three populated collections, I will build the agent that decides which collection to query. The current system sends every query to a single search tool. I will replace this with three specialized tools and an intent classification layer:

| Tool | Collection | Routes When | Example |
|---|---|---|---|
| `search_docs` | `docs_rag` | Conceptual / setup question | "How do I set up KServe?" |
| `search_code` | `code_rag` | Config / code lookup | "Show webhook YAML for notebooks" |
| `search_issues` | `issues_rag` | Troubleshooting / errors | "OOMKilled errors on KFP" |

The agent is defined as a Kagent CRD following the project spec. It classifies intent (conceptual / debugging / configuration), invokes the appropriate tool, and for complex queries chains multiple calls — e.g., search docs for the concept, then search code for the specific YAML.

**MCP Server** — Expand the skeleton in `kagent-feast-mcp/` to expose all three tools via Model Context Protocol. This enables Cursor, Claude Desktop, or any MCP-compatible IDE to query the knowledge base directly. Following the "thin context" pattern: return a ~150-token golden snippet + validation URL, offloading synthesis to the developer's local LLM.

**Citation Engine** — Every response includes structured citations: file path, section heading, direct URL, and relevance score. The current system returns only a URL. I will return JSON with granular source attribution so users can verify answers against the original docs.

### 2.3 Phase 3: Evaluation, Hardening, Deployment (Weeks 9–12)

**Golden Data** — Curate 50+ Q&A pairs covering the most common Kubeflow queries with ground-truth answers and exact citations. Benchmark retrieval using RAGAS metrics: context precision, answer recall, factual groundedness. Run as a KFP pipeline for continuous regression testing.

**Feedback Loop** — Thumbs up/down in the frontend. Log every interaction (query, retrieved chunks, response, feedback). Bad responses feed back into the Golden Dataset for iterative improvement.

**Hardening** — Connection pooling (PR #159). Input sanitization per OWASP LLM Top 10. Retry logic with exponential backoff + jitter for Milvus and KServe. Graceful degradation when tools fail ("Live code context is currently unreachable"). Guardrails for output safety.

**Infrastructure** — Kubernetes manifests for the complete stack. Helm chart scaffolding for OCI deployment per the spec. CI/CD via GitHub Actions for container builds and code scanning. Architecture documentation, setup guide, and contribution guide for future maintainers.

---

## 3. Detailed Timeline

| Week | Dates | Deliverables | Milestone |
|---|---|---|---|
| Bond | May 1–24 | Deep-dive codebase, local dev env, design doc review | Dev environment working |
| 1 | May 25–31 | Semantic chunking for doc pipeline + metadata tagging | Improved doc ingestion |
| 2 | Jun 1–7 | Code ingestion pipeline (YAML + Python AST parsing) | `code_rag` collection |
| 3 | Jun 8–14 | Issues pipeline into dedicated collection | All 3 collections live |
| 4 | Jun 15–21 | Schema finalized, integration tests, checkpoint | Phase 1 complete |
| 5 | Jun 22–28 | Three search tools replacing single tool | Multi-tool working |
| 6 | Jun 29–Jul 5 | Agent routing: intent classification + tool selection | Routing logic |
| 7 | Jul 6–12 | Midterm. Citation engine + structured responses | Midterm eval |
| 8 | Jul 13–19 | MCP server with thin-context pattern | IDE integration |
| 9 | Jul 20–26 | Golden Data (50+ Q&A pairs) + RAGAS evaluation | Eval framework |
| 10 | Jul 27–Aug 2 | Frontend feedback loop + interaction logging | Feedback live |
| 11 | Aug 3–9 | Hardening: guardrails, retry, sanitization | Production-ready |
| 12 | Aug 10–16 | Helm charts, deployment manifests, documentation | IaC complete |
| Final | Aug 17–24 | Testing, cleanup, blog post, final evaluation | Project complete |

**Stretch goals (if ahead of schedule):**
- OpenTelemetry distributed tracing for end-to-end latency monitoring
- KServe scale-to-zero configuration to minimize idle cloud costs
- Declarative Kagent CRD spec for GitOps-friendly agent management
- Katib integration for hyperparameter tuning of RAG pipeline (chunk size, top_k, temperature)

---

## 4. About Me

I am a software engineer at Dell Technologies with over two years of experience building AI-powered applications and cloud-native infrastructure. Here is why I think I am a strong fit:

**I have already built a simpler version of this system.** My AI Agent project uses FastAPI to orchestrate LLM inference workflows, containerized with Docker, deployed on Google Cloud Run with CI/CD. The docs-agent uses the same stack: WebSocket server, LLM via KServe, containers on Kubernetes. The gap is scale and sophistication, not fundamental architecture.

**I can design multi-service systems.** FraudShield, my real-time fraud detection platform, has 7 microservices (Kafka, Redis, PostgreSQL), a LightGBM model achieving 0.954 AUC on 590K+ transactions, and SHAP explainability for transparent decisions. The multi-tool agentic architecture follows the same pattern: receive input, route to the right service, aggregate results, return structured output.

**These are my daily tools.** Python, FastAPI, Docker, CI/CD (GitHub Actions), REST APIs, and Kubernetes basics are part of my daily work at Dell. I built data pipelines, internal dashboards, and automation tools for enterprise storage infrastructure (PowerStore, PowerFlex, PowerMax).

**I ship production code.** At Dell I work with cross-functional teams (architects, SREs, product managers) using Agile methodology. I write tests, do code reviews, and deliver on deadlines. This maturity is directly applicable to working with open-source mentors.

**Relevant technologies:** Python, FastAPI, WebSocket, Docker, Kubernetes, GCP, CI/CD (GitHub Actions), LLM integration (GROQ, KServe), PyTorch, scikit-learn, LightGBM, Kafka, Redis, PostgreSQL, SHAP

---

## 5. Contributions to Kubeflow

**PR #159 — Persistent Milvus connection and model caching** (fixes Issue #28). Introduced `MilvusSearchClient` singleton that lazily initializes the TCP connection, collection handle, and SentenceTransformer model on first use, then reuses across all subsequent calls. On failure, resets state for automatic reconnection. Applied to both `server/app.py` and `server-https/app.py`. Eliminates ~2–5s model loading + ~50–100ms TCP overhead per request.
Link: https://github.com/kubeflow/docs-agent/pull/159

**PR — Unit test suite for server application** (addresses Issue #44). Added 30 test cases covering `MilvusSearchClient` (lazy init, connection reuse, encoder caching, error recovery, similarity calculation, content truncation), `execute_tool` (known/unknown tools, malformed args, citation dedup), `health_check`, `TOOLS` config validation, `SYSTEM_PROMPT` content, WebSocket message parsing, and environment config defaults. All tests use `unittest.mock` — no external services required.

**Community engagement** — Active in `#kubeflow-contributors` on CNCF Slack since March 2026. Introduced myself, discussed the Agentic RAG project architecture with the community, and shared both PRs for review feedback.

---

## 6. Availability and Commitment

- **Hours per week:** 25–30 hours (I will adjust my work schedule to accommodate GSoC)
- **Timezone:** IST (UTC+5:30) — overlap with US mentors in evening IST / morning US
- **Communication:** CNCF Slack daily, weekly video sync with mentors, GitHub PRs/issues
- **No planned absences** during the coding period (May–August 2026)
- **Work arrangement:** I will coordinate with my employer to ensure GSoC commitments are met

---

## References

1. kubeflow/docs-agent: https://github.com/kubeflow/docs-agent
2. Project spec: `gsoc2026_agentic_rag.md` in docs-agent repo
3. Kubeflow GSoC 2026: https://www.kubeflow.org/events/upcoming-events/gsoc-2026/
4. KFP docs: https://www.kubeflow.org/docs/components/pipelines/
5. Kagent: https://www.kagent.dev/
6. MCP: https://modelcontextprotocol.io/
7. RAGAS evaluation: https://docs.ragas.io/
8. GSoC 2025 blog: https://blog.kubeflow.org/gsoc/community/kubeflow/2025/09/06/kubeflow-and-gsoc2025.html
