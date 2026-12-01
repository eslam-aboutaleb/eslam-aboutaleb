<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0d1117,50:1F6FEB,100:58A6FF&amp;height=220&amp;section=header&amp;text=Eslam%20Ehab&amp;fontSize=70&amp;fontColor=ffffff&amp;fontAlignY=35&amp;desc=Senior%20AI%20%2F%20Fullstack%20Engineer&amp;descSize=18&amp;descAlignY=55&amp;animation=fadeIn&amp;duration=2000" width="100%"/>
</p>

<p align="center">
  <strong>Forward Deployed Engineer · AI & Full-Stack · From Idea to Production</strong>
</p>


<p align="center">
  <a href="https://eslam-ehab-portfolio.vercel.app/" title="Explore my portfolio"><img src="https://img.shields.io/badge/Portfolio-Visit-3F5BDC?style=flat-square&amp;logo=vercel&amp;logoColor=white" alt="Visit my portfolio"/></a>
  <a href="https://www.linkedin.com/in/eslamaboutaleb"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/></a>
  <a href="mailto:eslamehababoutaleb@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Contact by email"/></a>
  <a href="https://github.com/eslam-aboutaleb"><img src="https://img.shields.io/badge/GitHub-Projects-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub projects"/></a>
</p>

---
I work across the boundary between users, product, and engineering to take ideas from discovery to production. I can move between frontend, backend, AI integrations, data, infrastructure, and deployment, choosing the tools and architecture that fit the problem.

- **Discover & shape:** understand workflows, constraints, and what success should look like.
- **Design & build:** translate requirements into clear architecture, APIs, data models, and user experiences.
- **Ship & operate:** deliver deployable software with testing, observability, security, and maintainability.

## Core Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Product Engineering</h3>
      <p>End-to-end implementation · Prototyping · System design · Technical discovery · Customer-focused delivery</p>
    </td>
    <td width="50%" valign="top">
      <h3>AI & Agentic Systems</h3>
      <p>LLM integrations · Agent orchestration · Tool calling · MCP · Structured outputs · Provider routing</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Backend & Data</h3>
      <p>FastAPI · Spring Boot · Flask · REST APIs · Async services · PostgreSQL · Redis · Vector search</p>
    </td>
    <td width="50%" valign="top">
      <h3>Frontend & Delivery</h3>
      <p>React · TypeScript · Responsive UI · Docker · CI/CD · GitHub Actions · Cloud platforms · Terraform</p>
    </td>
  </tr>
</table>

---

## Featured Projects

### [Ragnor — Domain-Agnostic RAG Toolkit](https://github.com/eslam-aboutaleb/ragnor)

A reusable Python toolkit for building retrieval-augmented generation systems without coupling core retrieval machinery to a particular application domain.

- Document chunking, embedding interfaces, and pluggable vector-store backends.
- Hybrid retrieval combining vector similarity with lexical search strategies.
- Idempotent ingestion, background embedding jobs, and stale-job recovery.
- Retrieval evaluation with metrics such as Precision@K, Recall@K, and MRR.

**Stack:** Python · SQLAlchemy · PostgreSQL/pgvector · Qdrant · Chroma · FAISS · pytest  
[Explore the repository →](https://github.com/eslam-aboutaleb/ragnor)

### [Ticket Classification — Multilingual Topic Discovery & Routing](https://github.com/eslam-aboutaleb/ticket-classification)

A domain-agnostic pipeline for grouping customer-service tickets, technical requests, and claims, then routing new inputs against the discovered categories.

- Multilingual embeddings, Unicode normalization, PII masking, and pluggable domain profiles.
- HDBSCAN topic discovery with a dataset-driven cluster count; optional automatic K selection with K-Means.
- Classification against saved categories, with open-set detection and review routing for unfamiliar or ambiguous inputs.
- Tenant-scoped model storage, durable training jobs, approval gates, and container deployment with CI checks.

**Stack:** Python · FastAPI · scikit-learn · HDBSCAN · Embeddings · SQLite · Docker · GitHub Actions

[Explore the repository →](https://github.com/eslam-aboutaleb/ticket-classification)

### [Polymarket AI Trading Bot & Research Workspace](https://github.com/eslam-aboutaleb/polymarket-ai-trading)

An AI-assisted workspace for prediction-market research, portfolio monitoring, strategy experimentation, and trading automation.

- Research agents for market context, news, sentiment, and trader activity.
- Strategy workflows for copy trading, market making, inverse positioning, and latency-arbitrage research.
- Paper trading and backtesting to evaluate strategy behavior before live execution.
- Portfolio analytics, execution monitoring, configurable risk limits, and stop-loss/take-profit controls.

**Stack:** Python · FastAPI · React · PostgreSQL · Redis · Docker · LLM integrations · Polymarket/Polygon  
[Explore the repository →](https://github.com/eslam-aboutaleb/polymarket-ai-trading)

<sub>Built for research and strategy experimentation. Historical backtests and AI-generated analysis do not guarantee future trading results.</sub>

### [Shortlisted — Job-Hunting Plugin for Your AI Agent](https://github.com/eslam-aboutaleb/shortlisted)

A job-hunting plugin for the AI agent you already use. Connect it to Claude Code, Codex, or any MCP client, and your agent finds roles, screens and rates them against your CV, and prepares applications you control.

- MCP tools for search, screening, fit rating, application preparation, and form answering.
- Review-first workflow where nothing is submitted without you, plus an opt-in autopilot mode.
- Deterministic verification of every application claim against your own CV before it can be used.
- Web dashboard for your CV, targets, standing answers, job feeds, and per-application review.

**Stack:** Python · FastAPI · React · TypeScript · MCP · PostgreSQL/pgvector · Redis · Celery · Playwright · Docker  
[Explore the repository →](https://github.com/eslam-aboutaleb/shortlisted)

### [Insurance Claims RAG Assistant](https://github.com/eslam-aboutaleb/insurance-claims-rag-assistant)

A full-stack assistant prototype for a fictional insurer, demonstrating how domain-grounded AI can work with validated business workflows.

- Policy-coverage answers with source citations and hybrid retrieval.
- Agent tools for claim-status lookup and validated, two-step claim submission.
- Authentication, streaming responses, audit events, and database-backed workflows.
- Retrieval evaluation and tests for important API and security boundaries.

**Stack:** Python · Google ADK · LiteLLM · FastAPI · PostgreSQL/pgvector · React · Docker Compose  
[Explore the repository →](https://github.com/eslam-aboutaleb/insurance-claims-rag-assistant)

<sub>Demonstration project using synthetic data; it is not affiliated with a real insurance company.</sub>

### [Ace Your Interview](https://github.com/eslam-aboutaleb/ace-your-interview)

An adaptive interview-preparation platform combining AI-assisted practice and structured learning across backend, frontend, system design, and AI engineering.

- Level-aware question and quiz generation with source-grounding checks.
- FSRS-based spaced repetition and flashcards with Anki interoperability.
- Mock interview sessions with rubric-based feedback.
- RAG chat, learning progress, and a React-based user experience.

**Stack:** Python · FastAPI · React · TypeScript · RAG · MCP · LLM integrations · Docker  
[Explore the repository →](https://github.com/eslam-aboutaleb/ace-your-interview)

### [Workshop Reservation Service](https://github.com/eslam-aboutaleb/Workshop-reservation)

A full-stack booking system focused on transactional correctness, concurrency, and safe retries.

- Capacity-safe reservations designed to prevent overselling under concurrent requests.
- Idempotency keys for retry-safe operations.
- User-scoped reservation access and administrator controls.
- Server-Sent Events for live availability updates, with database migrations and tests.

**Stack:** Python · FastAPI · PostgreSQL · React · Docker Compose · pytest  
[Explore the repository →](https://github.com/eslam-aboutaleb/Workshop-reservation)

---

## Technology Toolkit

| Area | Technologies |
| --- | --- |
| **Languages** | Python, Java, TypeScript, JavaScript, C |
| **Backend** | FastAPI, Spring Boot, Flask, REST APIs, asynchronous services, WebSockets, SSE |
| **Frontend** | React, TypeScript, JavaScript, HTML, CSS, Tailwind CSS |
| **AI & Agent Systems** | Google ADK, LangGraph, LangChain, LiteLLM, MCP, A2A, tool calling |
| **RAG & Data** | Embeddings, hybrid retrieval, PostgreSQL, pgvector, SQLAlchemy, Redis, MongoDB, Qdrant, Chroma |
| **Cloud & Infrastructure** | Google Cloud, AWS, Docker, Docker Compose, Terraform / IaC |
| **Engineering & Delivery** | pytest, API testing, GitHub Actions, CI/CD, observability, automated quality checks |

---

## Let's Connect

<p>
  <a href="https://www.linkedin.com/in/eslamaboutaleb"><strong>LinkedIn</strong></a> ·
  <a href="mailto:eslamehababoutaleb@gmail.com"><strong>Email</strong></a> ·
  <a href="https://github.com/eslam-aboutaleb"><strong>GitHub</strong></a>
</p>
