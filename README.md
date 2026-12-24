# Piyush Kumar — AI Engineer

**LLM applications · RAG · Agents · Python · FastAPI · AWS**

[LinkedIn](https://www.linkedin.com/in/piyush-kumar-iiita/) · Gurugram, India

---

## About

- **2 years of industry ML experience**: Generative AI / ML Engineer at Saatirmind Softech (remote) and
  ML Engineer at navAjna Technologies on a Mercedes-Benz Driver Monitoring System program.
- Currently **Assistant Professor (CSE) at SGT University**, Gurugram, teaching Design & Analysis of
  Algorithms, Image & Video Processing and OOP in C++.
- **M.Tech, Information Technology, IIIT Allahabad** · GATE 2022 All India Rank 809.

## Industry work

### Docflow — production agentic RAG · Saatirmind Softech (Jul 2025 – Jul 2026)
- End-to-end agentic RAG: document chunking, hybrid dense + sparse (BM25) retrieval, Reciprocal Rank
  Fusion and cross-encoder reranking before LLM answer generation.
- Async **FastAPI** microservice (Pydantic v2, 5 REST endpoints) over namespace-isolated Pinecone vector
  stores with chunk-level source attribution; end-to-end query latency under 1.5 s.
- Dockerized services, logging of every agent action and reranker score, and a React monitoring dashboard.

*(Company code, not public.)* Architecture write-up with diagrams and design choices:
[docs/docflow-architecture.md](https://github.com/piyush6334/Agentic-RAG-Document-Intelligence/blob/main/docs/docflow-architecture.md)

### Driver Monitoring System · navAjna Technologies, Mercedes-Benz program (Sep 2024 – Jul 2025)
- Real-time CNN and YOLO models for in-cabin driver monitoring, validated against Euro NCAP and
  EU GSR (DDAW/ADDW) driver-state protocols.
- Large-scale video-data pipelines, fatigue and distraction features (PERCLOS, head pose, gaze), and
  Dockerized deployment with R&D teams in Oman and Germany.

*(Company code, not public.)*

## Shipped

### Doc Intel: cited answers from your documents (Dec 2026)
Local hybrid retrieval that lets an AI agent (Claude Code, Codex, Cursor) answer questions from PDFs,
Word files and notes with a page citation for every fact, and say "not found" instead of guessing.
- Own BM25 (with stemming) + dense embeddings (bge-small via fastembed), fused with Reciprocal Rank
  Fusion, optional cross-encoder rerank; page-aware chunking and an incremental index.
- Measured on BEIR SciFact (nDCG@10): BM25 0.673 · dense 0.706 · **hybrid 0.714**. The MiniLM reranker
  scored 0.671 there, which is reported in the README rather than hidden.
- Runs on a laptop CPU with no API keys or vector database. pytest suite with GitHub Actions CI.

**Code (MIT):** [Agentic-RAG-Document-Intelligence](https://github.com/piyush6334/Agentic-RAG-Document-Intelligence) ·
**Packaged agent skill (paid):** [Agensi listing](https://agensi.io/skills/doc-intel-cited-answers-from-your-pdfs-docs)

## 2027 build log

Three production-style AI projects, each with tests, Docker, CI/CD, a live demo and measured results.
Each repository goes public when its project ships.

| Project | What it is | Status |
|---|---|---|
| **GST Circular Assistant** | Multimodal RAG over Indian GST circulars: table and scanned-page parsing, hybrid search + reranking, date-aware versioning, evaluation | Planned · Mar – Apr 2027 |
| **Campus Ops Agent** | LangGraph + MCP agent for faculty follow-ups, with human approval before any message and per-user permissions | Planned · Apr – May 2027 |
| **SQL Analyst Agent** | Text-to-SQL with read-only guardrails; LoRA fine-tuned small model vs API model, with routing | Planned · May – Jun 2027 |

## Tech

**Used in production:** Python · FastAPI · Pydantic · Pinecone · BM25 + RRF + cross-encoder reranking ·
Docker · PyTorch · YOLO · OpenCV · Git · Linux

**Building with in 2027:** LangGraph · MCP · PostgreSQL + pgvector · RAGAS · Langfuse · LoRA (Unsloth) ·
GitHub Actions · AWS · Terraform
