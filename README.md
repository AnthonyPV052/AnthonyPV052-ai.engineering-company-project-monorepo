# 🏢 AI-Powered Enterprise Operations Platform

[![Python](https://img.shields.io/badge/Python-3.12+-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-green)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-16-purple)](https://nextjs.org)
[![4Geeks Academy](https://img.shields.io/badge/4Geeks-Academy-blue)](https://4geeksacademy.com)

**A full-stack monorepo demonstrating AI-augmented enterprise systems** — from intelligent agents and RAG pipelines to real-time operations dashboards and supplier management. Built for restaurant chain **Brasaland** as a capstone project for 4Geeks Academy's AI Engineering program.

---

## 📋 Table of Contents

- [What Is This?](#-what-is-this)
- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [Tech Stack](#-tech-stack)
- [Architecture Overview](#-architecture-overview)
- [Project Structure](#-project-structure)
- [Quick Start](#-quick-start)
- [What's Inside](#-whats-inside)
- [Screenshots](#-screenshots)
- [Demo](#-demo)
- [Roadmap](#-roadmap)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## 🎯 What Is This?

This repository is an **AI Engineering capstone project** that builds a complete internal operations platform for **Brasaland**, a 14-location restaurant chain operating across Colombia and Florida.

It showcases **end-to-end AI integration** in a real-world business context:

- 🤖 **AI Agents** that assist with operations, supplier management, and customer service
- 🧠 **RAG (Retrieval-Augmented Generation)** pipelines that ground AI responses in company knowledge
- 🔄 **Workflow automation** for incident tracking, reporting, and notifications
- 📊 **Predictive analytics** for sales forecasting and operational planning
- 🖥️ **Full-stack applications** — Next.js frontends, FastAPI backends, real-time event systems
- 🔒 **Enterprise-grade** security, telemetry, and audit logging

> This is not a toy project. It simulates the complexity of production AI systems deployed in a real company.

---

## ❓ The Problem

**Brasaland** grew from a single restaurant to 14 locations across two countries — but its operations still ran on WhatsApp messages, spreadsheets, and manual calls.

- **Felipe Guerrero (Operations Director)** had no real-time visibility into what was happening at each location.
- **Mariana Restrepo (CEO)** couldn't see consolidated metrics across the chain.
- **Lucía Fernández (Procurement)** negotiated supplier deals without consolidated spend data.
- **Incidents** were reported via WhatsApp, never categorized, and easily lost.

The company needed a **centralized, AI-augmented platform** — not just another dashboard, but a system that could reason, learn, and automate.

---

## ✅ The Solution

This monorepo delivers:

| Capability | Implementation |
|------------|---------------|
| 🏷️ **Centralized Incident Management** | AI-powered triage, categorization, and routing |
| 🤖 **Intelligent Agents** | Specialized agents for operations, procurement, customer support |
| 📚 **Company Knowledge Base** | RAG pipeline over Brasaland's internal docs (allergens, loyalty, waste protocols) |
| 📊 **Predictive Analytics** | ML models for sales forecasting (Random Forest, time-series) |
| 🔄 **Workflow Automation** | Automated incident → action → notification pipelines |
| 🖥️ **Full-Stack Apps** | Backoffice dashboard, public website, application portal |
| 🔒 **Security & Compliance** | NIST AI RMF audit, OWASP Top 10, telemetry, audit logging |
| 🗄️ **Supplier Management** | Directory API with CRUD, search, and supplier profiles |

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|------------|---------|
| **Python 3.12+** | Core runtime |
| **FastAPI** | REST API framework |
| **LangGraph** | Agent orchestration & workflows |
| **Celery + Redis** | Async task queue & message broker |
| **PostgreSQL + pgvector** | Primary database + vector search |
| **Qdrant** | Vector database for RAG |
| **FastEmbed / OpenAI API** | Embeddings & LLM inference |
| **SQLModel / SQLAlchemy** | ORM & data modeling |
| **Pydantic** | Data validation & settings |

### Frontend
| Technology | Purpose |
|------------|---------|
| **Next.js 16 (React 19)** | Website & backoffice dashboard |
| **Tailwind CSS** | Styling |
| **TypeScript** | Type-safe frontend code |

### AI & Data
| Technology | Purpose |
|------------|---------|
| **scikit-learn** | ML models (Random Forest, time-series CV) |
| **pandas / numpy** | Data processing & analysis |
| **Matplotlib** | Data visualization |

### Infrastructure
| Technology | Purpose |
|------------|---------|
| **Docker Compose** | Service orchestration |
| **uv** | Python package management |
| **MCP (Model Context Protocol)** | Agent tool integration |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  Public       │  │  Backoffice   │  │  Application     │      │
│  │  Website      │  │  Dashboard    │  │  Portal          │      │
│  │  (Next.js)    │  │  (Next.js)    │  │  (HTML static)   │      │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘      │
└─────────┼──────────────────┼───────────────────┼────────────────┘
          │                  │                   │
          ▼                  ▼                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                        API Layer (FastAPI)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  Auth &       │  │  Incident     │  │  Supplier         │      │
│  │  Security     │  │  Management   │  │  Directory API    │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  Chat & SSE   │  │  Agent        │  │  Reporting        │      │
│  │  Real-time    │  │  Graph        │  │  Module           │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                      Service Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  Celery       │  │  RAG          │  │  ML Models       │      │
│  │  Workers      │  │  Pipeline     │  │  (Forecasting)   │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  Memory       │  │  Agent        │  │  Email/Notify    │      │
│  │  System       │  │  Skills       │  │  Services        │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                      Data Layer                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  PostgreSQL   │  │  Qdrant       │  │  Redis            │      │
│  │  + pgvector   │  │  (Vectors)    │  │  (Cache/Queue)   │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │  Raw Data     │  │  Processed    │  │  Eval Datasets   │      │
│  │  (CSV/JSON)   │  │  Data         │  │  & KPIs          │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
ai-engineering-company-project-monorepo/
│
├── 📄 Root config
│   ├── .env.example           # Environment variables template
│   ├── .gitignore             # Git ignore rules
│   ├── docker-compose.yml     # Multi-service container orchestration
│   ├── README.md              # ← You are here
│   └── README.es.md           # Spanish version
│
├── 🤖 .agents/                # AI agent system configuration
│   ├── rules/                 # Agent behavioral rules
│   ├── skills/                # Installed agent skills
│   └── skills-lock.json       # Skills manifest
│
├── 🤖 agents/                 # Agent patterns, templates & tools
│   ├── _template/             # Agent creation template
│   └── tools/                 # Agent tool documentation
│
├── 📱 apps/                   # Production applications
│   ├── supplier-directory-api/  # FastAPI supplier directory
│   └── talent-pipeline-tracker/ # Next.js talent tracking app
│
├── 🔍 audit/                  # UX/design audit reports
│   ├── before/                # Screenshots before redesign
│   └── after/                 # Screenshots after redesign
│
├── 📊 data/                   # Data layer
│   ├── eval/                  # Evaluation datasets & scripts
│   ├── pipelines/             # ETL & RAG pipeline code
│   ├── process/               # Processed/transformed data
│   ├── raw/                   # Raw input data (CSV, JSON)
│   ├── incidents.json         # Incident records
│   ├── profiles.json          # User/company profiles
│   ├── suppliers.json         # Supplier directory data
│   └── users.json             # User accounts
│
├── 📚 docs/                   # Comprehensive documentation
│   ├── architecture/          # System architecture & ADRs
│   ├── assets/images/         # Diagrams, screenshots, figures
│   ├── context/               # Company & project context
│   ├── guides/               # Developer guides (testing, agents)
│   ├── reports/              # Technical reports & evaluations
│   ├── company-knowledge-base/ # Brasaland-specific knowledge
│   ├── rag/                  # RAG system design
│   ├── security/             # OWASP, NIST AI RMF, security docs
│   ├── telemetry/            # Telemetry schemas & plans
│   ├── nightly-export.md
│   ├── serialization-audit.md
│   └── serialization-verification.md
│
├── 🔌 mcps/                  # MCP server configurations
│   └── brasaland/
│
├── 🧠 memory-bank/           # AI agent persistent memory
│   ├── progress.md
│   ├── projectbrief.md
│   └── techContext.md
│
├── 🗄️ migrations/            # Database migration scripts
│   ├── 001_create_job_runs.sql
│   ├── 002_celery_dead_letter_queue.sql
│   └── 003_create_agent_memory.sql
│
├── 📦 packages/               # Shared packages
│   └── shared/               # @repo/shared-types (TypeScript)
│
├── 📄 rfp-requests/           # RFP document artifacts
│   └── brasaland/
│
├── ⚙️ scripts/               # Automation & analysis scripts
│   ├── analysis/             # ML model training & evaluation
│   ├── analyze_incidents.py
│   ├── analyze.py
│   ├── generate_test_rfps.py
│   ├── nightly_export.py
│   ├── run_full_e2e.py
│   ├── run_rfp_part2.py
│   ├── run_rfp_part3.py
│   ├── run_rfp_pipeline.py
│   └── seed_incidents.py
│
├── 🖥️ services/               # Backend services
│   ├── Dockerfile
│   ├── api/                  # FastAPI main application
│   │   ├── chat/             # Real-time chat & SSE
│   │   ├── graph/            # LangGraph agent workflows
│   │   ├── memory/           # Agent memory system
│   │   ├── routes/           # API route handlers
│   │   ├── snapshots/        # Data snapshots
│   │   ├── telemetry/        # Telemetry collection
│   │   └── tests/            # Backend tests
│   ├── reporting/            # Reporting module
│   └── job_runner.py         # Background job executor
│
├── 🛠️ skills/                 # Reusable AI agent skills
│   ├── _template/
│   ├── code-review/
│   ├── data-analysis/
│   └── research/
│
├── 📦 src/                    # Shared TypeScript source (@repo/*)
│   ├── data/                 # Sample data modules
│   ├── types/                # Shared type definitions
│   └── utils/                # Shared utility functions
│
├── 🧪 tests/                  # Test suite
│   └── pipelines/            # Pipeline integration tests
│
├── 🌐 uis/                    # User interfaces
│   ├── Dockerfile
│   ├── application/          # Job application portal
│   ├── backoffice/           # Operations backoffice (Next.js)
│   └── website/              # Public website (Next.js)
│
└── 🔄 workflows/              # Workflow definitions & docs
```

---

## 🚀 Quick Start

### Prerequisites

- **Docker & Docker Compose** (recommended for backend)
- **Python 3.12+** (for local development)
- **Node.js 20+** (for frontend)
- **uv** (`curl -LsSf https://astral.sh/uv/install.sh | sh`)

### 1. Clone & Environment

```bash
git clone https://github.com/AnthonyPV052/ai-engineering-company-project-monorepo.git
cd ai-engineering-company-project-monorepo
cp .env.example .env
# Edit .env with your secrets (see .env.example for required fields)
```

### 2. Start Backend Services (Docker)

```bash
docker compose up -d
```

This starts:
- **FastAPI backend** on `http://localhost:8020`
- **Celery worker** for async tasks
- **Qdrant** vector database on port 6333
- **Redis** for caching & message broker

### 3. Run Backend Tests

```bash
uv run --project services/api pytest
```

### 4. Start Frontend (Local)

```bash
cd uis/website
npm install
npm run dev
# Visit http://localhost:3000
```

Or for the backoffice dashboard:

```bash
cd uis/backoffice
npm install
npm run dev
# Visit http://localhost:3001
```

---

## 🎮 What's Inside

### 🤖 AI Agents & Workflows
The `services/api/graph/` directory contains **LangGraph-based agent workflows** that orchestrate multi-step AI tasks — from incident triage to supplier communication.

```python
# Example: An agent workflow node (simplified)
class IncidentTriageNode:
    def run(self, state: AgentState) -> AgentState:
        # Classify incident severity using LLM
        # Route to appropriate team
        # Log to audit trail
        return state
```

### 🧠 RAG Pipeline
The RAG system in `data/pipelines/rag.py` and `docs/rag/` grounds LLM responses in Brasaland's internal knowledge — menu items, allergen info, supplier contracts, waste protocols.

### 📊 Predictive Analytics
Scripts in `scripts/analysis/` demonstrate:
- **Random Forest** sales forecasting with time-series cross-validation
- **Model evaluation** with learning curves and KPI tracking
- **YoY ratio prediction** for covers served

### 🔒 Security & Compliance
- NIST AI RMF audit report (`docs/reports/nist-ai-rmf-report.md`)
- OWASP Top 10 2025 baseline & corrections (`docs/security/`)
- Prompt injection guardrails (`services/api/guardrails.py`)
- Rate limiting & authentication

---

## 📸 Screenshots

> [PENDIENTE: Insertar captura del dashboard de incidencias]

> [PENDIENTE: Insertar captura del backoffice de operaciones]

> [PENDIENTE: Insertar captura del portal de aplicación]

> [PENDIENTE: Insertar captura del flujo de agente con RAG]

## 🎥 Demo

> [PENDIENTE: Insertar GIF de navegación del backoffice]

> [PENDIENTE: Insertar GIF de flujo de creación y resolución de incidencias]

> [PENDIENTE: Insertar enlace de video demo]

---

## 🗺️ Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| **Phase 1** | Foundation: API, auth, data models | ✅ Complete |
| **Phase 2** | Incident management system | ✅ Complete |
| **Phase 3** | RAG pipeline & company knowledge base | ✅ Complete |
| **Phase 4** | AI agents & LangGraph workflows | ✅ Complete |
| **Phase 5** | Real-time events & SSE notifications | ✅ Complete |
| **Phase 6** | Agent memory system | ✅ Complete |
| **Phase 7** | Frontend: website, backoffice, application portal | ✅ Complete |
| **Phase 8** | Security audit & compliance (NIST AI RMF, OWASP) | ✅ Complete |
| **Phase 9** | Telemetry & monitoring | ✅ Complete |
| **Phase 10** | Talent pipeline tracker | 🔄 In Progress |
| **Phase 11** | Multi-agent collaboration & task delegation | 📅 Planned |
| **Phase 12** | Production deployment & CI/CD | 📅 Planned |

---

## 🔭 Future Improvements

- [ ] **Multi‑agent orchestration**: Enable agents to delegate tasks to each other (e.g., Support Agent → Procurement Agent)
- [ ] **Real-time streaming agent responses**: Full event-stream for agent reasoning steps
- [ ] **Agent evaluation framework**: Automated scoring of agent outputs against ground truth
- [ ] **Expanded RAG corpus**: Add more company knowledge documents, integrate with external APIs
- [ ] **CI/CD pipeline**: GitHub Actions for automated testing, linting, and deployment
- [ ] **Monorepo workspace configuration**: Add root `package.json` and `pyproject.toml` for `uv workspace` and `npm workspaces`
- [ ] **End-to-end tests**: Playwright or Cypress for full-stack integration tests
- [ ] **Observability**: Integrate with OpenTelemetry for distributed tracing
- [ ] **Supplier recommendations**: ML-powered supplier matching based on incident patterns
- [ ] **Mobile app**: Flutter or React Native companion app for restaurant managers

---

## 📄 License

This project is developed as part of the **AI Engineering Career Program** at [4Geeks Academy](https://4geeksacademy.com). It is intended for educational and portfolio purposes.

---

<div align="center">
  <sub>
    Built with ❤️ for the AI Engineering capstone · 
    <a href="https://4geeksacademy.com">4Geeks Academy</a>
  </sub>
</div>

---

## How to start

1. **Use this repository as a template** and create your own project repo.
2. **Clone** your repository (or open it in Codespaces).
3. **Replace** `CONTEXT.md` with the full context for your assigned company.
4. **Review** each top-level folder `README.md` to understand intended responsibilities (`apps/`, `data/`, `skills/`, etc.).
5. **Start implementing** milestone deliverables in `apps/`, reusing `packages/shared/` and `data/` as needed.

---

## Run locally without Docker

The Brasaland backend can be started locally with Redis and Qdrant instead of
Docker. The commands below assume Linux, `uv`, and a Python version supported
by `services/api/pyproject.toml` are installed.

### 1. Install backend dependencies

From the repository root:

```bash
cd services/api
uv sync
```

Make sure `services/api/.env` contains the required application settings. In
particular, the RAG query endpoint uses `LLM_GATEWAY`, `LLM_API_KEY`,
`EMBED_MODEL`, and `GEN_MODEL` when they are configured.

### 2. Start Redis

In a separate terminal:

```bash
redis-server --daemonize yes --bind 127.0.0.1 --port 6379
redis-cli ping                    # expected: PONG
```

### 3. Start Qdrant

Download the Qdrant binary once from the repository root, then start it in a
separate terminal:

```bash
mkdir -p .local/bin .local/qdrant
curl -L --fail --silent --show-error \
	https://github.com/qdrant/qdrant/releases/download/v1.15.5/qdrant-x86_64-unknown-linux-gnu.tar.gz \
	| tar -xz -C .local/bin

QDRANT__STORAGE__STORAGE_PATH="$PWD/.local/qdrant" \
	.local/bin/qdrant --uri http://127.0.0.1:6333
```

```bash
set -a && . ./services/api/.env && set +a

QDRANT_URL=http://127.0.0.1:6333 \
  services/api/.venv/bin/python - <<'PY'
from data.pipelines.rag import setup

print(setup())
PY
```


Qdrant is available at `http://127.0.0.1:6333`.

### 4. Start the API

In another terminal, from `services/api`:

```bash
cd services/api
set -a && . ./.env && set +a
REDIS_URL=redis://127.0.0.1:6379/0 \
QDRANT_URL=http://127.0.0.1:6333 \
	uv run uvicorn main:app --reload --host 127.0.0.1 --port 8020
```

The API is available at `http://127.0.0.1:8020`. Verify it with:

```bash
curl http://127.0.0.1:8020/health
```

### 5. Start Celery and Flower (optional)

Celery is required for asynchronous pipeline tasks. Run the worker in a
separate terminal:

```bash
cd services/api
REDIS_URL=redis://127.0.0.1:6379/0 \
	uv run celery -A celery_app worker --loglevel=INFO -E
```

Flower is optional and provides a task monitor at `http://127.0.0.1:5555`:

```bash
cd services/api
REDIS_URL=redis://127.0.0.1:6379/0 \
	uv run python -m flower \
	--broker=redis://127.0.0.1:6379/0 flower \
	--port=5555 --address=127.0.0.1
```

The knowledge-base query endpoint is then available at:

```text
POST http://127.0.0.1:8020/knowledge/query
```

For example:

```bash
curl -X POST http://127.0.0.1:8020/knowledge/query \
	-H 'Content-Type: application/json' \
	-d '{"question":"¿Cuál es el protocolo de alérgenos?"}'
```

---

## Milestones (reference)

| Milestone | Focus        | Typical deliverables                        |
| --------- | ------------ | ------------------------------------------- |
| 0         | Prework      | Environment setup, first prompts            |
| 1         | Web          | Corporate website, forms, SEO               |
| 2         | Programming  | Business logic, scoring, calculations       |
| 3         | AI-driven UI | AI-generated interfaces                     |
| 4         | Next.js      | Portals, loyalty app, operations UI         |
| 5         | Backend      | Central API (locations, menus, sales, etc.) |
| 6         | Telemetry    | Data pipeline, dashboards                   |
| 7         | RAG & Memory | Semantic knowledge base, search             |
| 8         | Agents       | Support, onboarding, training agents        |
| 9         | Workflows    | n8n automations                             |
| 10        | Real-time    | Live dashboards, alerts, streaming          |

---

## Links

- [4Geeks Academy — AI Engineering](https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia)
- [How to start a coding project](https://4geeks.com/lesson/how-to-start-a-project)

---

## Contributors

This template was built as part of the 4Geeks Academy AI Engineering Career Program by [@marcogonzalo](https://www.linkedin.com/in/marcogonzalo) and [@alezanchezr](https://x.com/alesanchezr) and many other contributors. Find out more about our [AI Engineering Course](https://4geeksacademy.com/en/career-programs/ai-engineering), and [other courses](https://4geeksacademy.com/en/program-comparison).

You can find other templates and resources like this at the [4Geeks Academy GitHub page](https://github.com/4geeksacademy).

_This template is maintained by 4Geeks Academy for the AI Engineering track. For exclusive use in the programme._
