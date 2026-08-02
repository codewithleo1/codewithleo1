# Hey, I'm Suraj Chopade 👋

**AI Engineer · Agentic Systems · LLMs · RAG · Production AI**

I build autonomous AI systems — multi-agent pipelines, RAG-powered backends, and production-ready APIs. Based in Mumbai 🇮🇳. Shipping under **[Code With Leo](https://github.com/codewithleo1)**.

> *"Ship real systems. Learn in public. Build what matters."*

---

## 🚀 Shipped

### 🔭 [SwarmTrace — Multi-Agent Observability Platform](https://github.com/codewithleo1/SwarmTrace) · [![Live](https://img.shields.io/badge/Live-swarm--trace.vercel.app-0EA5E9?style=flat&logo=vercel)](https://swarm-trace.vercel.app)

Open-source observability + time-travel debugging for AI agent pipelines. Records every agent action as an OpenTelemetry span tree — fork execution from any past step, edit a prompt, replay only downstream agents. No re-running the full pipeline.

**Key features:** Interactive span tree · Time-travel replay · LLM-as-a-judge scoring · Webhook alerts · Dashboard metrics · Multi-tenancy · Docker self-hosting

`FastAPI` `asyncpg` `Neon PostgreSQL` `LangGraph` `Groq LLaMA 3.3 70B` `OpenTelemetry` `React` `@xyflow/react` `JWT Auth` `Docker Compose` `Render` `Vercel`

---

### 🔴 [EADA — Enterprise Autonomous Data Analyst](https://github.com/codewithleo1/eada)

Multi-agent AI platform for autonomous data analysis — built across 9 phases on CPU-only hardware using free tools.

`LangGraph` `Gemini 2.5 Flash` `Groq LLaMA 3.3 70B` `FastAPI` `PostgreSQL` `Redis` `Qdrant` `React` `TypeScript` `Docker Compose` `Nginx` `GitHub Actions`

---

### 🟣 [AEGIS — Autonomous Enterprise Helpdesk](https://github.com/codewithleo1/AEGIS-Autonomous-Enterprise-Grid-Intelligence-System) · [![Employee Dashboard](https://img.shields.io/badge/Live-Employee_Dashboard-4F46E5?style=flat&logo=vercel)](https://aegis-autonomous-enterprise-grid-in-seven.vercel.app/) [![IT Agent Dashboard](https://img.shields.io/badge/Live-IT_Agent_Dashboard-4F46E5?style=flat&logo=vercel)](https://aegis-autonomous-enterprise-grid-in-alpha.vercel.app/)

Enterprise helpdesk AI — JWT auth, RBAC, 6 business tools via native Groq tool-calling, per-session Redis memory, ticket scoping by role.

`Groq LLaMA 3.3 70B` `FastAPI` `Async SQLAlchemy` `Supabase PostgreSQL` `Upstash Redis` `Pydantic v2` `React 18` `Vite` `Tailwind CSS` `Docker` `GitHub Actions` `JWT Auth`

---

### ⚡ [ACSA — Autonomous Customer Support Agent](https://github.com/codewithleo1/Autonomous-Customer-Support-Agent)

Multi-agent customer support system — intent classifier → ReAct agent → critic → escalation. Real-time WebSocket streaming. 25/25 tests passing.

`LangGraph` `Groq LLaMA 3.3 70B` `ChromaDB` `Redis` `FastAPI` `WebSocket` `Streamlit` `GitHub Actions` `uv`

---

### 💼 [AI Sales CRM Assistant](https://github.com/codewithleo1) · [![Live Demo](https://img.shields.io/badge/Live-Visit_App-6366F1?style=flat&logo=vercel)](https://ai-sales-crm-nu.vercel.app) [![API Docs](https://img.shields.io/badge/API-FastAPI_Docs-009688?style=flat&logo=fastapi)](https://ai-sales-crm-ehv0.onrender.com/docs)

AI-powered CRM — $7.4M pipeline dashboard, AI churn prediction, one-click email drafting in 3 tones, real email delivery via Resend, Kanban pipeline.

`Groq LLaMA 3` `FastAPI` `Supabase PostgreSQL` `Resend` `React 18` `Recharts` `Zustand` `Render` `Vercel`

---

### 🟢 [Green Job Agent](https://github.com/codewithleo1/Green-Job-Agent) · [![Live Demo](https://img.shields.io/badge/Live-Streamlit-FF4B4B?style=flat&logo=streamlit)](https://green-jobs-career-advisor.streamlit.app/)

Autonomous AI career advisor for green job transitions — login system, RBAC, full run history, PDF export, 25 automated tests.

`Groq LLaMA 3.3 70B` `DuckDuckGo Search` `Streamlit` `SQLite` `bcrypt` `fpdf2` `pytest` `uv`

---

### 📄 [DocuRAG — Intelligent Document Retrieval](https://github.com/codewithleo1/RAG-Application-with-Dynamic-Document-Uploads) · [![Live Demo](https://img.shields.io/badge/Live-Streamlit-FF4B4B?style=flat&logo=streamlit)](https://docurag-intelligence.streamlit.app/)

Dynamic document upload pipeline with semantic search — upload any doc, ask questions, get cited answers with source references.

`LangChain` `ChromaDB` `FastAPI` `HuggingFace Embeddings` `Streamlit`

---

## 🔨 Currently Building

### 🔧 [SelfHeal API](https://github.com/codewithleo1/selfheal-api)
**Autonomous API Drift & Schema Remediation Agent**

When a third-party API breaks your integration, SelfHeal detects the failure, fetches the vendor's latest OpenAPI spec, diffs it against your code, rewrites the broken function, validates it, and opens a PR — automatically. No human intervention required.

**Pipeline:** Detect (log analyzer) → Crawl (OpenAPI differ) → Patch (code rewriter) → PR (GitHub automation)

Phases 0–2 complete (60%). Phases 3–4 in progress — async job queue, live progress UI, production deploy.

`FastAPI` `LangGraph` `Groq LLaMA 3.3 70B` `Claude claude-sonnet-4-6` `GitHub API` `Supabase` `Upstash Redis` `React 18` `TypeScript` `Vite` `Railway` `Vercel` `Sentry` `GitHub Actions`

---

### 🎓 [Miss Nova — 3D AI Learning Companion](https://github.com/codewithleo1/3D-AI-Tutor)

AI tutor that generates personalized learning roadmaps and teaches each topic through a chat-style flow + quiz system. Phase 2 of 4 complete — 3D avatar (Three.js + Ready Player Me) coming next.

`Groq LLaMA 3.3 70B` `FastAPI` `Neon PostgreSQL` `React 18` `Three.js` `Ready Player Me` `Groq Whisper` `Monaco Editor`

---

## 🛠️ Stack

```
LLMs & APIs     Groq (LLaMA 3.3 70B) · Gemini 2.5 Flash · Claude Sonnet 4.6 · Groq Whisper
Agentic AI      LangGraph · Tool Calling · ReAct · MCP · CrewAI
RAG             ChromaDB · Qdrant · FAISS · LangChain · LlamaIndex · HuggingFace Embeddings
Observability   OpenTelemetry · SwarmTrace · Sentry · Structured Logging
Backend         FastAPI · WebSocket · Async SQLAlchemy · Pydantic v2 · SlowAPI · asyncpg
Databases       PostgreSQL · Redis · SQLite · Supabase · Upstash · Neon
Auth & Security JWT · bcrypt · API Key Auth · RBAC · GitHub OAuth
Frontend        React 18 · Vite · TypeScript · Tailwind CSS · shadcn/ui · Recharts · Zustand · Three.js · Streamlit
DevOps          Docker · Docker Compose · Nginx · GitHub Actions · Render · Railway · Vercel
ML / DS         Scikit-learn · PyTorch · Pandas · NumPy · Evidently
Email           Resend
Package Mgmt    uv · pip · npm
```

---

## 📬 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Suraj_Chopade-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/suraj-4b9323268)
[![GitHub](https://img.shields.io/badge/GitHub-codewithleo1-181717?style=flat&logo=github)](https://github.com/codewithleo1)
[![Email](https://img.shields.io/badge/Email-surajchopade50@gmail.com-EA4335?style=flat&logo=gmail)](mailto:surajchopade50@gmail.com)
[![HackerNews](https://img.shields.io/badge/HackerNews-CodeWithLeo-FF6600?style=flat&logo=ycombinator)](https://news.ycombinator.com/user?id=CodeWithLeo)

---
