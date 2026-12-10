<h1 align="center">Hey, I'm Thomas 👋</h1>

<p align="center">
  <b>Software Engineering Student @ EAFIT University · Co-Founder of Zolutio Tech · Medellín, Colombia</b><br/>
  Backend systems · AI agents · Real-time pipelines<br/>
  <b>Open to software engineering internships</b>
</p>

<p align="center">
  <a href="https://linkedin.com/in/thomasosoriozambrano">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:tosorioz@eafit.edu.co">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

## About me

I build backend systems and AI-powered pipelines with end-to-end ownership — from API design to deployment and observability. I care about systems that are simple, reliable, and solve real problems for real users.

Currently focused on: **agentic AI systems**, **LLM orchestration**, and **event-driven backends**.

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)

**Backend & Infrastructure**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**AI & LLMs**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=google&logoColor=white)

---

## Featured Projects

### 🚗 [SWQ — Driver Safety Platform for Transport Fleets](https://github.com/thomaszambrano/SWQ)
> **Startup I co-founded** · Co-Founder & Lead Engineer

Real-time GPS telemetry per driver plus on-device drowsiness detection — the [detection engine](https://github.com/thomaszambrano/App-Iglu) runs MediaPipe Face Landmarker in the browser via WASM and never uploads a frame. Now rebuilding it from the ground up: event contract and ADRs, a 14-table schema with range-partitioned telemetry, write access enforced by Postgres roles with column-level grants and append-only triggers, and 593 tests against a real database in CI. The evaluation harness was designed **before** the detector, so nothing gets trained that can't be measured.

`Python` `FastAPI` `PostgreSQL` `React 19` `TypeScript` `MediaPipe (WASM)` `OpenCV` `Capacitor (Android)` `pytest`

---

### 🏎️ [F1 Pit Wall — Autonomous Data Agent](https://github.com/thomaszambrano/F1)
> Personal project · agent design and evaluation

Analysis agent on the Claude Agent SDK, backed by an in-process MCP server of five tools over the OpenF1 API. Run deliberately **without shell access**, so all computation lives inside the tools and every figure in its report traces back to one tool call. Along the way I found a result of my own was false — a degradation figure that looked like it replicated across two circuits was non-identifiable at one of them — and fixed the tool rather than the number: it now declares the parameter non-identifiable instead of returning a confident value.

`Python` `Claude Agent SDK` `MCP` `OpenF1 API` `pandas`

---

### 🏥 WhatsApp AI Scheduling Agent — Hospital de Guarne
> Freelance · real hospital in Antioquia, Colombia

Event-driven backend that automates medical appointment scheduling over WhatsApp, in production with real patients. Messages route through Evolution API → FastAPI webhook → Redis Streams → Gemini LLM → hospital HIS, with rate limiting, JWT auth and explicit rules for when a conversation stops being the agent's and becomes a human's.

`FastAPI` `LangGraph` `Google Gemini` `Redis Streams` `Supabase` `Docker Compose`

---

### 🤖 [Sentinel — Agentic DevOps](https://github.com/nicolas344/Sentinel-SoftServe)
> Industry project with **SoftServe** · Backend & AI Engineer

AI co-pilot for DevOps incident response. Ingests Prometheus alerts, correlates Loki logs, and runs a LangGraph agent that performs root-cause analysis via RAG over internal runbooks — streamed in real time via Supabase.

`FastAPI` `LangGraph` `GPT-4o-mini` `ChromaDB` `Prometheus` `Loki` `Grafana` `Docker`

---

### ⚖️ [Jurisprudencia CO — RAG Search over Case Law](https://github.com/thomaszambrano/Sinfo)
> Personal project · retrieval and product

Semantic search over Colombian Constitutional Court rulings. Users ask in natural language and get the relevant rulings back with citations, instead of guessing keywords.

`Next.js 15` `TypeScript` `Gemini embeddings` `pgvector` `Supabase`

---

### 🧠 [Self-Improvement Agent — Memory & Reflection Benchmark](https://github.com/thomaszambrano/Self-ImprovementAgent)
> Personal project · agent evaluation

Does written self-reflection measurably improve an LLM agent across episodes? Three arms — no memory, raw episode memory, retrieved reflection — over a fixed grid of six seeds, with token cost recorded per run, so the gain is measured against controls rather than asserted.

`Python` `LLM agents` `evaluation design` `YAML experiment grid`

---

### 🗄️ [DFSha — Distributed File System in Go](https://github.com/thomaszambrano/DFS-Topicos-Telematica)
> University project · distributed systems

Separate control and data planes over REST and gRPC, chunked storage across DataNodes, immutable versioning, heartbeat membership and end-to-end integrity checks. Python client included.

`Go` `gRPC` `REST` `Python` `Docker`

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=thomaszambrano&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=thomaszambrano&layout=compact&theme=tokyonight&hide_border=true" height="150"/>
</p>

---

<p align="center">
  <i>Open to software engineering internships · Medellín, Colombia / remote / Europe · tosorioz@eafit.edu.co</i>
</p>
