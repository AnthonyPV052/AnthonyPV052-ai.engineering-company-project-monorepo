# Setup Guide

> **Document:** Development Environment Setup  
> **Last Updated:** 2026-12-01  
> **Prerequisites:** Docker, Python 3.12+, Node.js 20+, uv

---

## 1. Prerequisites

### 1.1 System Dependencies

```bash
# Python (Linux/macOS)
# Check your Python version
python3 --version  # Must be 3.12+

# Install uv (fast Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Node.js (via nvm recommended)
nvm install 20
nvm use 20

# Docker & Docker Compose
docker --version
docker compose version
```

### 1.2 Codespaces (if using GitHub Codespaces)

This repository includes a `.devcontainer/` configuration. Simply open the repository in Codespaces and the environment will be pre-configured.

---

## 2. Repository Setup

### 2.1 Clone

```bash
git clone https://github.com/AnthonyPV052/ai-engineering-company-project-monorepo.git
cd ai-engineering-company-project-monorepo
```

### 2.2 Environment Variables

```bash
cp .env.example .env
```

Edit `.env` and set at minimum:

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection string | ✅ Required |
| `JWT_SECRET_KEY` | Secret for JWT token signing | ✅ Required |
| `REDIS_PASSWORD` | Redis authentication password | ✅ Required |
| `LLM_GATEWAY` | LLM API endpoint URL | Depends |
| `LLM_API_KEY` | API key for LLM inference | Depends |

---

## 3. Backend Setup

### 3.1 Docker Compose (Recommended)

```bash
# Start all services
docker compose up -d

# Check logs
docker compose logs -f backend

# Run tests
docker compose exec backend uv run pytest
```

### 3.2 Local Development (Without Docker)

```bash
# Navigate to the API service
cd services/api

# Install dependencies
uv sync

# Run database migrations
uv run alembic upgrade head

# Seed initial data
uv run python seed.py

# Start development server
uv run uvicorn main:app --reload --port 8020
```

### 3.3 Run the Celery Worker

```bash
# In a separate terminal
cd services/api
uv run celery -A celery_app worker --loglevel=INFO
```

---

## 4. Frontend Setup

### 4.1 Public Website

```bash
cd uis/website
npm install
npm run dev
# → http://localhost:3000
```

### 4.2 Backoffice Dashboard

```bash
cd uis/backoffice
npm install
npm run dev
# → http://localhost:3001
```

---

## 5. Running Tests

### 5.1 Backend Tests

```bash
# From root using uv
uv run --project services/api pytest

# With coverage
uv run --project services/api pytest --cov=routes --cov=security --cov-report=term-missing
```

### 5.2 Frontend Tests

```bash
cd uis/website
npm test -- --coverage
```

### 5.3 Pipeline Tests

```bash
uv run --project services/api pytest tests/pipelines/ -v
```

---

## 6. Common Tasks

| Task | Command |
|------|---------|
| Seed incident data | `uv run python scripts/seed_incidents.py` |
| Generate test RFPs | `uv run python scripts/generate_test_rfps.py` |
| Run nightly export | `uv run python scripts/nightly_export.py` |
| Run full E2E test | `uv run python scripts/run_full_e2e.py` |
| Evaluate model | `uv run python scripts/analysis/model_eval.py` |
| Train Random Forest | `uv run python scripts/analysis/randomforest.py` |

---

## 7. Troubleshooting

### 7.1 Qdrant Version Warning

If you see `qdrant-client` version mismatch warnings during RAG operations, ensure the client version matches the server:

```bash
# Check current versions
docker compose exec qdrant qdrant --version
uv run --project services/api pip show qdrant-client
```

### 7.2 Redis Connection

If Redis authentication fails, verify `REDIS_PASSWORD` matches between `.env` and Docker Compose configuration.

### 7.3 PostgreSQL / pgvector

The database uses the `pgvector` extension. Verify it's enabled:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

---

*For additional help, check the documentation in `docs/guides/` or consult the relevant `README.md` in each sub-project.*