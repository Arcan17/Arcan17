# Hi, I'm Bastian 👋

### Python Backend & Applied AI Engineer

**I build production APIs, AI agents and RAG systems** — with FastAPI, LangGraph, PostgreSQL, Docker and CI/CD.
📍 Viña del Mar, Chile &nbsp;·&nbsp; 🌐 Open to remote roles worldwide

&nbsp;

[![AI Company OS](https://img.shields.io/badge/AI_Company_OS-Case_Study-6366F1?style=for-the-badge&logoColor=white)](https://arcan17.github.io/ai-company-os-showcase/)
[![DocuSeguro](https://img.shields.io/badge/DocuSeguro-Live_Product-22C55E?style=for-the-badge&logoColor=white)](https://docuseguro.cl)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/bastian-altamirano)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white)](mailto:bast-1996@hotmail.com)

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

![LangGraph](https://img.shields.io/badge/LangGraph-7C3AED?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_Claude-D97706?style=flat-square&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square&logoColor=white)

![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFC832?style=flat-square&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

## 🚀 Featured Projects

### 🧩 [AI Company OS](https://github.com/Arcan17/ai-company-os-showcase) — Teams of AI agents with human approval &nbsp;·&nbsp; **[Case study ↗](https://arcan17.github.io/ai-company-os-showcase/)**
<p align="center"><img src="https://raw.githubusercontent.com/Arcan17/ai-company-os-showcase/main/docs/media/demo.gif" alt="AI Company OS demo: pending decision, approval, traceability and a forbidden order blocked by the engine" width="720" /></p>

Multi-tenant platform where each company gets a team of AI *roles* with **real permissions**: a decision only the owner can take, a **full audit trail** of every tool call, and a closed tool catalog — so what is forbidden (buying, messaging customers) simply doesn't exist for the agents. A local LLM can *propose* a plan; **the rules engine validates it** and nothing runs without a human confirming. Built spec-driven and **proven, not promised**: a cross-tenant isolation matrix generated from the live OpenAPI, a static tenancy audit, and a real engine race condition root-caused (reproduced 8/8 without a browser), fixed with an atomic transition and pinned with deterministic tests. Honest about its limits: local prototype, simulated WhatsApp/email, fictitious data.
`FastAPI` `SQLAlchemy` `React` `TypeScript` `Playwright` `Ollama` `Docker` `Podman` — **926 tests · 198 security mutations · 32 browser E2E**

---

### 🛡️ [EvalGate](https://github.com/Arcan17/evalgate) — Regression gate for AI agents &nbsp;·&nbsp; **[New ↗](https://github.com/Arcan17/evalgate)**
Small, deterministic-first harness that **evaluates AI agents and fails CI when they get worse**. Behaviour is described as YAML cases (expected answers, tools that must or must not be called, step/cost/latency limits), agents connect through thin adapters (Python function, HTTP, command), and every run is compared with a **versioned baseline** with per-case fingerprints. A critical case leaving `pass`, or a pass-rate/cost/latency regression past a threshold, makes the gate exit non-zero. Honest by design: a run with no usable data is reported as **`NOT MEASURED`** with its own exit code (never as success) and can never become a baseline. Optional LLM judge is off by default and clearly labelled. Verified, not promised: 40 mutation checks (each breaks one property and a test must notice), README figures checked against their source in CI, and a documented real regression ("refunds without approval") caught by the gate.
`Python` `PyYAML` `jsonschema` `pytest` `GitHub Actions` `Spec Kit` — **171 tests · 40 mutation checks**

---

### 🔒 [DocuSeguro](https://docuseguro.cl) — Privacy-first Document AI &nbsp;·&nbsp; **[Live Product ↗](https://docuseguro.cl)**
Full-stack SaaS in production. Ask questions about contracts, invoices and reports in plain language — **PII (RUT / email / phone) is stripped before reaching the LLM**, so sensitive data never leaves your organization unmasked. Multi-tenant with **JWT + RBAC** (Owner / Admin / Editor / Read-only), per-document access control, **activity log** exportable to Excel / Word / PDF, and encrypted storage with real deletion. Supports PDF and DOCX. Multi-provider LLM (Groq · Anthropic · OpenAI) with SSE streaming and explainable citations. Built with Chilean **Ley 21.719** data-protection compliance in mind. Currently serving real users in beta.
`FastAPI` `Next.js 14` `PostgreSQL` `ChromaDB` `spaCy` `Groq` `Anthropic` `OpenAI` `Docker` `Vercel` `Railway`

---

### 🧭 [TalentTrust AI](https://github.com/Arcan17/talenttrust-ai) — AI Recruiting Copilot
Turns a **CV + a job vacancy** into a verifiable, explainable **candidate dossier**: a **deterministic 0–100 fit score** with a six-factor breakdown (the **LLM only explains the number, never sets it**, so scores stay reproducible), evidence-based skills, neutral inconsistencies, suggested interview questions, a **fairness guard** that excludes sensitive attributes from scoring, a **human-recorded final decision** (non-binding AI recommendation), and **PDF export**. Multi-tenant (JWT + RBAC), immutable audit log, on-demand delete + TTL. Full-stack **Next.js** dashboard; built spec-driven; **deterministic offline tests — no paid LLM calls in CI**.
`FastAPI` `pgvector` `SQLAlchemy 2.0` `Next.js` `TypeScript` `ReportLab` `Docker` `CI/CD` — **97 tests**

---

### 🎯 [JobOps AI](https://github.com/Arcan17/jobops-ai) — AI-powered Job-Search CRM
Paste a job → get a **defensible hybrid fit score** (deterministic weighted components + **pgvector** embeddings; the LLM only *explains* the result, **never sets the number**, so scores stay reproducible) → generate recruiter outreach, track applications on a status board, and run a **rule-based recruiter safety check** that flags scam signals. Full-stack with a **Next.js** dashboard; built spec-driven; **deterministic offline tests — no paid LLM calls in CI**.
`FastAPI` `pgvector` `SQLAlchemy 2.0` `Next.js` `TypeScript` `Docker` `CI/CD` — **35 tests**

---

### 🎟️ [AgentDesk AI](https://github.com/Arcan17/agentdesk-ai)
Human-in-the-loop AI **SupportOps** platform. A **LangGraph** workflow (classifier → retriever → draft → critic → decision) drafts support replies grounded in a **pgvector** knowledge base; operators **approve / edit / reject** and low-confidence cases auto-escalate. Multi-tenant (JWT + RBAC), audit log, metrics, **HMAC-signed webhooks** with bounded Celery retries, and a Next.js dashboard. Built spec-driven; **deterministic offline tests — no paid LLM calls in CI**.
`FastAPI` `LangGraph` `pgvector` `Celery` `Redis` `Next.js` `Docker` `CI/CD` — **42 tests**

---

### 🤖 [AgentForge](https://github.com/Arcan17/agentforge)
Production multi-agent research pipeline with **LangGraph** and **FastAPI**. 5-node pipeline (Planner → Researcher → Analyst → Critic → Writer), human-in-the-loop approval, real-time SSE streaming, cost tracking and a Next.js dashboard.
`LangGraph` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker` — **123 tests**

---

### 🏛️ [legal-launch-review](https://github.com/Arcan17/legal-launch-review) — Claude Code Skill
Published **Claude Code skill** that audits AI/SaaS apps for legal and privacy risks before going live in Chile — checks PDPA (Ley 21.719) compliance, Terms of Service gaps, liability exposure, and data-retention obligations. Open-source and installable in any Claude Code project.
`Claude Code` `Skill` `Privacy` `Legal` `Chile`

---

### ⚙️ [IntegrationOps](https://github.com/Arcan17/integrationops)
Backend platform for data ingestion, async job processing, HMAC-signed webhooks and operational audit trails. JWT auth + RBAC (admin/operator/viewer), Celery/Redis workers, Next.js dashboard.
`FastAPI` `Celery` `Redis` `PostgreSQL` `Docker` `CI/CD` — **100+ tests**

---

### 🏠 [Real Estate ETL Pipeline](https://github.com/Arcan17/real-estate-etl) &nbsp;·&nbsp; **[Live Demo ↗](https://real-estate-etl-production.up.railway.app)**
End-to-end ETL for Chilean property listings. Scraping with anti-bot fingerprinting, Polars transforms, DuckDB analytics, FastAPI REST layer and Streamlit dashboard with Excel export.
`Python` `Scrapling` `Polars` `DuckDB` `FastAPI` `Streamlit` `Docker`

---

## 📊 GitHub Stats

<p align="left">
<img height="160" src="https://github-readme-stats.vercel.app/api?username=Arcan17&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Arcan17&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />
</p>

---

*Every project ships with tests, Docker, CI/CD and clear documentation — because production code needs to be maintainable, not just functional.*
