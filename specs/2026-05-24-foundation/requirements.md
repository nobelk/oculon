# Requirements — Foundation

Phase: 0
Date: 2026-05-24
Branch: spec/phase-0-foundation

## Context

Oculon's attribution engine can't exist without a working ingestion pipeline. This phase establishes the project skeleton, data model, canonical trajectory schema, and ingestion API — the foundation every subsequent phase builds on. Per the mission (integration-first principle), the ingestion path must accept trajectory data from day one via a JSON envelope API, enabling teams to instrument existing workflows without framework-specific adapters.

The tech stack is locked (Python 3.11+, FastAPI, SQLAlchemy 2.0, Postgres 16, Redis, MinIO) and the architectural invariants — idempotent ingestion, tenant isolation via RLS, versioned canonical schema — must be enforced from the first migration.

## Scope

- **0.1 Project scaffolding** — Repository structure, `pyproject.toml` with uv/ruff/mypy/pytest, Docker Compose (Postgres, Redis, MinIO), Alembic setup, CI (GitHub Actions), pre-commit hooks.
- **0.2 Data model and storage** — Tenant, trajectory, agent_in_trajectory, and attribution tables. Row-level security policies. SQLAlchemy 2.0 async models. S3/MinIO client with tenant-namespaced keys. Full schema migration.
- **0.3 Canonical trajectory schema** — Pydantic models (TrajectoryStep, AgentInfo, Outcome, Trajectory) with `schema_version` field. Required vs optional field distinction. Forward/backward compatibility rules. JSON serialization with JSONL storage for raw payloads. Schema validation tests with golden trajectories. Server-side idempotency key generation (content hash of canonical form). Dual storage: persist both original raw payload (S3) and parsed canonical form (Postgres).
- **0.4 Ingestion API** — `POST /api/v1/trajectories` (JSON envelope) and `GET /api/v1/trajectories/:id` endpoints. Validate payload, store raw in S3, write metadata to Postgres. Idempotent via server-side content hash as idempotency key with unique constraint on `(tenant_id, idempotency_key)`. API key auth middleware. Per-tenant rate limiting. Health check endpoint (`GET /health`). Integration tests.

## Non-goals

- **0.5 Basic LLM critic pipeline** — Deferred. The critic, instructor integration, Celery tasks, and scoring logic will be addressed in a subsequent phase once ingestion is proven.
- **0.6 Attribution status tracking** — Deferred. Status lifecycle, dead-letter reaper, and retry logic depend on the critic pipeline.
- **Abstract adapter interface** — Deferred to Phase 1. Phase 0's ingestion API accepts JSON directly without an adapter abstraction layer.
- Dashboard or frontend work (Phase 2).
- LangGraph adapter (Phase 1).
- OTel export (Phase 3).

## Decisions

- **Stack as specified.** All dependencies from `specs/tech-stack.md` apply without modification for this phase's scope.
- **Wire format: JSON envelope.** The `POST /api/v1/trajectories` endpoint accepts a single JSON document (`application/json`) containing the full trajectory (steps array, metadata, outcome). Raw payloads are stored in S3 as JSONL for replay. This aligns with FastAPI/Pydantic's native parsing and avoids custom JSONL stream handling. Note: CLAUDE.md and tech-stack.md references to "JSONL ingestion" refer to the storage format, not the wire format.
- **Idempotency: server-side content hash.** The server computes a content hash of the canonical trajectory form and uses it as the idempotency key. Clients do not need to generate keys. Note: CLAUDE.md and tech-stack.md say "client-generated" — these should be updated to "content-hash-based" to match the actual design.
- **New dependency to flag.** Identify and document any testing or development dependency not listed in `tech-stack.md` (e.g., `httpx` for async test client, `testcontainers` for integration tests, `factory-boy` or similar for test fixtures). Add to `pyproject.toml` under dev dependencies with rationale.

### Open questions

- [ ] Async vs sync SQLAlchemy sessions — FastAPI is async-native, but Celery workers (coming in a later phase) are sync. For this scoped phase (no Celery workers), only async sessions are needed. Define models without session coupling so sync sessions can be added later. Recommendation: async for API now, plan for sync worker sessions when 0.5 is implemented.
- [ ] MinIO bucket naming convention — single bucket with tenant-prefixed keys, or one bucket per tenant? Single bucket is simpler operationally; per-tenant buckets give stronger isolation. Align with the RLS-in-Postgres approach.
- [ ] Pydantic model inheritance strategy — flat models vs base class hierarchy for trajectory schema versioning. Flat is simpler; hierarchy enables shared validation logic across schema versions.
- [ ] CI provider details — GitHub Actions is specified, but decide on: matrix strategy (Python versions), whether to run integration tests in CI (requires Docker-in-Docker or service containers), and artifact caching strategy.
- [ ] API key provisioning strategy — keys per-tenant stored in Postgres with bcrypt hash, or delegated to Auth0/Clerk machine-to-machine tokens? Align with Phase 4.5 key rotation requirement. For Phase 0, a simple hashed-key-in-Postgres approach may suffice.
- [ ] Rate limiting backend — Redis-based (e.g., `slowapi` with Redis store) for multi-instance consistency, or defer to API gateway? Redis is already in the stack, making Redis-based limiting the natural fit.

## References

- `specs/mission.md` — Vision, integration-first principle, tenant isolation invariant
- `specs/tech-stack.md` — Full dependency table, technical constraints 1–8
- `specs/roadmap.md` — Phase 0 (tasks 0.1–0.6, exit criteria)
