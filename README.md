## Hi, I'm Sonal Singh

**Software Engineer – AI Systems & Backend (Java, Python)**, PetroIT Software Solutions, Gurugram (since Feb 2024).

I build production AI services and the backend around them: an MCP agent server, RAG with multi-model LLM routing, document-AI pipelines and event-driven ingestion services, plus the retries, access control, monitoring, evaluation gates and CI/CD that keep them reliable.

Right now I'm building a **PyTorch LoRA fine-tuning pipeline** for a vision-language model (Qwen3-VL 8B, ms-swift) that reads fields from inspection certificates, with **vLLM** serving on an internal GPU server behind our AI gateway.

---

## What I've built at work

| System | What I did |
|---|---|
| **Kalp** | Production MCP server (Java, Spring AI): 15 tools across six agents inside a multitenant SaaS platform; multi-model LLM routing and RAG on pgvector; JWT/OAuth2, Docker, Jenkins |
| **Model fine-tuning** | Data pipeline (PDF → images, human-verified JSONL, split by document), LoRA training with checkpoints/resume, field-level evaluation, 278 GPU-free unit tests; GPU server design with separate training and vLLM containers and a go/no-go gate |
| [**Anuvaad**](https://github.com/sonal0212/anuvaad-translation-platform) | Main developer. LLM translation chain with output validation, rate limits and a circuit breaker; work-stealing batch queue, retry queue, async API with webhooks |
| [**Flight61**](https://github.com/sonal0212/flight61-safety-analytics) | Event-driven telemetry ingestion (state machine, retries, dead-letter queue, circuit breaker), alerting, and a Claude-based Q&A assistant |
| [**Verifyd**](https://github.com/sonal0212/verifyd-pipeline-integrity-platform) | Document-AI pipelines that split, classify and extract fields, with human review of low-confidence results |

Links go to architecture write-ups; the source code is proprietary.

## Open source

| Project | What it does |
|---|---|
| [**model-governance-gate**](https://github.com/sonal0212/model-governance-gate) | MLOps release control: evaluation gates, A/B significance tests, two-person approval, MLflow tracking and registry, streaming drift monitoring (Kafka), one-command rollback. 104 tests, CI. |
| [**governed-mcp-data-server**](https://github.com/sonal0212/governed-mcp-data-server) | MCP server giving AI agents read-only data access with RBAC, PII masking, SQL guardrails and a tamper-evident audit log; AI asset inventory and knowledge graph (Neo4j optional). 98 tests, CI. |
| [**TaskFlow-AI**](https://github.com/sonal0212/TaskFlow-AI) | Spring Boot task manager with Spring AI suggestions, WebSocket collaboration, JWT refresh rotation and Redis caching. |
| [**Receipt-Slayer**](https://github.com/sonal0212/Receipt-Slayer) | OCR + LLM expense pipeline. Won the AI Trailblazer Hackathon 2026 (team). |

## Stack

**Backend:** Java (Spring Boot, Spring Security, Spring AI), Python (FastAPI), TypeScript (Node.js), SQL, PostgreSQL, REST, microservices, event-driven (Kafka, webhooks)
**GenAI & ML:** PyTorch, LoRA (ms-swift), vLLM, RAG, AI agents, MCP, pgvector, Qdrant, LangChain
**MLOps & Cloud:** MLflow, evaluation gates, drift monitoring, Docker, Kubernetes, AWS (EC2, S3), GitHub Actions, Jenkins, Prometheus, Grafana

---

[LinkedIn](https://www.linkedin.com/in/sonal-singh-dev) · [Portfolio](https://sonalsinghdev.netlify.app) · [Email](mailto:sonals02.singh@gmail.com)
