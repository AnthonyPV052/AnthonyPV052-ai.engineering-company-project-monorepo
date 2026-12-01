# Deployment Guide

> **Document:** Deployment Strategy & Infrastructure  
> **Last Updated:** 2026-12-01  
> **Status:** Reference document

---

## 1. Architecture Overview

The platform is designed to be deployed as a set of Docker containers orchestrated via Docker Compose, with potential for cloud-native deployment (AWS, GCP, Azure) in production.

---

## 2. Docker Deployment

### 2.1 Build & Run

```bash
# Build all images
docker compose build

# Start in detached mode
docker compose up -d

# Verify all services are healthy
docker compose ps
```

### 2.2 Services

| Container | Exposed Port | Purpose |
|-----------|-------------|---------|
| `brasaland-backend` | 8020 | FastAPI application |
| `brasaland-worker` | — | Celery async worker |
| `brasaland-qdrant` | 6333, 6334 | Vector database |
| `redis` | 6379 | Cache & message broker |

### 2.3 Volumes

| Volume | Mount Point | Purpose |
|--------|-------------|---------|
| `./services/api:/app` | Application code (hot-reload) |
| `./services/reporting:/app/reporting` | Reporting module |
| `./data:/app/data` | Data files |
| `./docs/company-knowledge-base:/app/docs/company-knowledge-base:ro` | Knowledge base (read-only) |

---

## 3. Production Considerations

### 3.1 Infrastructure

| Aspect | Recommendation |
|--------|---------------|
| **Database** | Managed PostgreSQL (Supabase, Neon, or AWS RDS) with pgvector |
| **Vector Store** | Qdrant Cloud or self-hosted Qdrant cluster |
| **Redis** | Managed Redis (Upstash, Redis Cloud, AWS ElastiCache) |
| **File Storage** | S3-compatible (AWS S3, MinIO, DigitalOcean Spaces) |
| **LLM Gateway** | OpenRouter, Together AI, or custom vLLM deployment |
| **CI/CD** | GitHub Actions for test → build → deploy |

### 3.2 Environment-Specific Configuration

```bash
# .env.production
DATABASE_URL=postgresql://user:pass@host:5432/brasaland
JWT_SECRET_KEY=<production-secret>
REDIS_PASSWORD=<strong-password>
REDIS_URL=redis://:<password>@host:6379/0
QDRANT_URL=https://qdrant-cloud-instance:6333
LLM_GATEWAY=https://api.openrouter.ai/v1
LLM_API_KEY=<api-key>
EMBED_MODEL=text-embedding-3-small
GEN_MODEL=openai/gpt-4o
```

### 3.3 Security Checklist

- [ ] JWT secret key rotated and stored in secrets manager
- [ ] Redis password set to a strong, random value
- [ ] CORS configured to allow only known origins
- [ ] Rate limiting enabled on all API routes
- [ ] Prompt injection guardrails active
- [ ] Audit logging enabled and shipping to external store
- [ ] All secrets removed from `.env` files, using environment variables or secrets manager
- [ ] HTTPS enforced at reverse proxy level
- [ ] Database connection uses TLS

---

## 4. CI/CD Pipeline (Proposed)

```yaml
# .github/workflows/ci.yml (suggested)
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
      - run: uv sync --project services/api
      - run: uv run --project services/api pytest --cov=routes

  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: cd uis/website && npm ci && npm test

  docker-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker compose build
```

---

## 5. Monitoring & Observability

| Tool | Purpose |
|------|---------|
| **Flower** | Celery task monitoring (built-in) |
| **Qdrant Dashboard** | Vector store metrics |
| **Prometheus + Grafana** | (Proposed) System metrics & alerting |
| **OpenTelemetry** | (Proposed) Distributed tracing |
| **Sentry** | (Proposed) Error tracking |

---

## 6. Backup Strategy

| Data | Frequency | Method |
|------|-----------|--------|
| PostgreSQL | Daily | `pg_dump` or managed DB snapshot |
| Qdrant snapshots | Weekly | `curl -X POST localhost:6333/snapshots` |
| Configuration | Per change | Git-tracked `.env.example` |
| Raw data files | Weekly | S3 bucket sync |

---

*This document should be updated as the deployment infrastructure evolves.*