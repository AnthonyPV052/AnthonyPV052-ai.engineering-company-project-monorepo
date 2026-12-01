# Architecture Decision Records

> **Document:** Key architectural decisions and their rationale  
> **Last Updated:** 2026-12-01

---

## ADR-001: Monorepo Structure

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-08-01 |
| **Context** | Multiple applications (API, frontends, agents) need to share types, utilities, and documentation. |
| **Decision** | Organize all code in a single monorepo with clear top-level directory separation (apps, packages, services, uis). |
| **Consequences** | ✅ Atomic cross-component changes; ✅ Shared types via `@repo/*`; ❌ Larger clone size; ❌ Requires workspace tooling. |

---

## ADR-002: FastAPI as API Framework

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-08-01 |
| **Context** | Need a Python web framework that supports async, automatic OpenAPI docs, and strong typing. |
| **Decision** | Use FastAPI over Django or Flask. |
| **Consequences** | ✅ Native async support; ✅ Pydantic integration for validation; ✅ Auto-generated OpenAPI spec; ❌ Smaller ecosystem than Django. |

---

## ADR-003: LangGraph for Agent Workflows

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-10-01 |
| **Context** | Agent orchestration requires explicit control flow, state management, and multi-step reasoning. |
| **Decision** | Use LangGraph (graph-based) over LangChain (chain-based). |
| **Consequences** | ✅ Explicit node/edge workflows; ✅ Better state management; ✅ Easier debugging of complex flows; ❌ Steeper learning curve. |

---

## ADR-004: Qdrant for Vector Storage

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-09-01 |
| **Context** | Need a vector database for RAG retrieval that can be self-hosted. |
| **Decision** | Use Qdrant over Pinecone or Weaviate. |
| **Consequences** | ✅ Self-hosted, no vendor lock-in; ✅ Good Docker support; ✅ Reasonable performance; ❌ Smaller community than Pinecone. |

---

## ADR-005: uv for Python Package Management

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-08-01 |
| **Context** | Need fast, reliable Python dependency management with workspace support. |
| **Decision** | Use uv over pip/poetry/pip-tools. |
| **Consequences** | ✅ 10-100x faster dependency resolution; ✅ PEP 517/660 compliant; ✅ Lock file support; ❌ Relatively new tool (2024). |

---

## ADR-006: Repository Reorganization (2026-12-01)

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2026-12-01 |
| **Context** | Root directory had 33 items causing clutter. Documentation scattered. Redundant top-level folders. |
| **Decision** | Moved 25 files to appropriate locations under docs/, data/, scripts/, uis/, .agents/. Kept only essential config at root. |
| **Consequences** | ✅ Clean, professional root; ✅ Consolidated docs tree; ✅ Clear separation of concerns; ❌ Requires updating local clones with new paths. |
| **Reference** | See [REORGANIZATION.md](../../REORGANIZATION.md) for full details. |

---

## ADR-007: Next.js with Turbopack

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-08-01 |
| **Context** | Frontend needs SSR, excellent DX, and compatibility with monorepo structure. |
| **Decision** | Use Next.js 16 with Turbopack for the backoffice, with webpack fallback for `@repo/*` resolution. |
| **Consequences** | ✅ Fast dev builds; ✅ Built-in SSR/SSE support; ✅ API rewrite proxying; ❌ Turbopack doesn't support external dir imports (requires webpack). |

---

## ADR-008: pgvector for Embedding Storage

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Date** | 2024-09-01 |
| **Context** | Agent memory embeddings need to be stored alongside relational data for consistency. |
| **Decision** | Use pgvector extension on PostgreSQL for agent memories, keep Qdrant for RAG document embeddings. |
| **Consequences** | ✅ ACID compliance for memory operations; ✅ Single database for most data; ✅ Consistent backup strategy; ❌ Qdrant adds operational complexity. |

---

*New ADRs should be added here when significant architectural decisions are made.*