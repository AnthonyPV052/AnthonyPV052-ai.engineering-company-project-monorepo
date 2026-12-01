# System Architecture

> **Document:** Architecture Overview  
> **Last Updated:** 2026-12-01  
> **Status:** Living document

---

## 1. System Context

The AI Engineering Company Platform is a **full-stack monorepo** that provides an intelligent operations management system for **Brasaland**, a 14-location restaurant chain operating in Colombia and Florida.

### 1.1 Domains

| Domain | Description | Key Components |
|--------|-------------|----------------|
| **Incident Management** | Centralized tracking, triage, and resolution of operational incidents across all locations | `services/api/incident_models.py`, LangGraph workflows |
| **Supplier Management** | Directory of suppliers, contact management, procurement data | `apps/supplier-directory-api/`, `data/suppliers.json` |
| **Company Knowledge** | RAG-augmented access to internal documentation | `data/pipelines/rag.py`, `docs/company-knowledge-base/` |
| **Talent Pipeline** | Recruitment and applicant tracking | `apps/talent-pipeline-tracker/` |
| **Operations Dashboard** | Real-time KPIs, metrics, and backoffice management | `uis/backoffice/` |

---

## 2. Architecture Principles

| Principle | Description |
|-----------|-------------|
| **Monorepo** | Single repository for all services, apps, and packages — enables atomic cross-component changes |
| **API-first** | All functionality exposed through FastAPI REST endpoints |
| **Event-driven** | Celery + Redis for async tasks; SSE for real-time notifications |
| **AI-augmented** | LLM inference, RAG retrieval, and agent workflows as first-class citizens |
| **Defense in depth** | Authentication, rate limiting, prompt injection guardrails, audit logging |

---

## 3. Component Architecture

### 3.1 Frontend Layer

| Application | Framework | Purpose |
|-------------|-----------|---------|
| **Public Website** (`uis/website/`) | Next.js 16 + React 19 | Company landing, information pages |
| **Backoffice Dashboard** (`uis/backoffice/`) | Next.js 16 + React 19 | Operations KPIs, incident management |
| **Application Portal** (`uis/application/`) | Static HTML | Job/supplier application forms |

### 3.2 API Layer

The FastAPI application (`services/api/`) serves as the central hub:

```
FastAPI Application
├── main.py                 # Application entry point, middleware, CORS
├── auth_models.py          # JWT-based authentication
├── security.py             # Security utilities
├── guardrails.py           # Prompt injection detection
├── rate_limiter.py         # API rate limiting
│
├── routes/                 # API route handlers
│   ├── auth.py
│   ├── incidents.py
│   └── ...
│
├── graph/                  # LangGraph agent workflows
│   ├── nodes.py            # Graph node definitions
│   ├── routing.py          # Agent routing logic
│   ├── state.py            # State management
│   └── workflow.py         # Workflow orchestration
│
├── chat/                   # Real-time chat system
│   ├── ws.py               # WebSocket handler
│   ├── events.py           # Event definitions
│   ├── generation.py       # LLM response generation
│   └── sessions.py         # Session management
│
└── memory/                 # Agent memory system
```

### 3.3 Service Layer

| Service | Role | Technology |
|---------|------|------------|
| **Celery Workers** | Async task execution | Celery + Redis |
| **RAG Pipeline** | Document retrieval & embedding | FastEmbed + Qdrant |
| **ML Models** | Sales forecasting | scikit-learn |
| **Reporting** | Report generation | `services/reporting/` |
| **MCP Servers** | Agent tool integration | `mcps/brasaland/` |

### 3.4 Data Layer

| Store | Purpose | Technology |
|-------|---------|------------|
| **PostgreSQL** | Primary database, structured data | + pgvector for embeddings |
| **Qdrant** | Vector database for RAG retrieval | |
| **Redis** | Cache, message broker, Celery backend | |
| **Filesystem** | Raw CSV/JSON data, company knowledge docs | `data/raw/`, `docs/company-knowledge-base/` |

---

## 4. Key Data Flows

### 4.1 Incident Triage Flow

```
Incident Report (UI) → POST /api/incidents
  → FastAPI validates & stores → Celery task enqueued
    → LangGraph Agent Workflow:
      1. Classify incident (LLM)
      2. Determine severity
      3. Route to appropriate team
      4. Log to audit trail
      5. Send notification (SSE)
  → Response returned to UI
```

### 4.2 RAG Query Flow

```
User Query → POST /api/chat
  → Embed query using FastEmbed
  → Search Qdrant for relevant chunks
  → Retrieve company knowledge documents
  → Build prompt with context
  → LLM generates grounded response
  → Response streamed via SSE
  → (Optional) Agent memory proposal generated
```

---

## 5. Security Architecture

| Layer | Implementation |
|-------|---------------|
| **Authentication** | JWT-based with access/refresh tokens |
| **Authorization** | Role-based access control |
| **Input Validation** | Pydantic schemas |
| **Prompt Injection** | Pattern-based guardrails (`services/api/guardrails.py`) |
| **Rate Limiting** | Token bucket algorithm (`services/api/rate_limiter.py`) |
| **Audit Logging** | All agent actions logged (`services/api/agent_audit.py`) |
| **Telemetry** | Structured event schemas (`docs/telemetry/`) |

---

## 6. Technology Decisions

| Decision | Rationale |
|----------|-----------|
| **FastAPI over Django/Flask** | Async support, Pydantic integration, auto OpenAPI docs |
| **LangGraph over LangChain** | More explicit graph-based workflow control, better for multi-agent |
| **Qdrant over Pinecone** | Self-hosted, no external API dependencies, good performance |
| **Next.js over React** | SSR, built-in API rewrites, excellent DX |
| **uv over pip/poetry** | 10-100x faster dependency resolution, PEP 517/660 compliant |

---

*This document evolves with the architecture. Update it when adding new components or changing data flows.*