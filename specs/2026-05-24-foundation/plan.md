# Plan — Foundation

Phase: 0 · Date: 2026-05-24

## 1. Project scaffolding

Goal: Runnable project skeleton with CI, linting, and local infrastructure.

- [ ] Create repository structure: `src/oculon/`, `tests/`, `dashboard/`, `docker/`
- [ ] Configure `pyproject.toml` with uv, ruff, mypy (strict), pytest
- [ ] Write Docker Compose: Postgres 16, Redis 7, MinIO
- [ ] Initialize Alembic with async Postgres connection
- [ ] Set up GitHub Actions workflow: lint (ruff) + type check (mypy) + test (pytest)
- [ ] Configure pre-commit hooks (ruff check, ruff format, mypy)
- [ ] Add `.env.example` with required environment variables *(addition beyond roadmap — practical for onboarding)*

## 2. Data model and storage

Goal: Postgres schema with tenant isolation and S3 storage client.

- [ ] Define SQLAlchemy 2.0 models: Tenant, Trajectory, AgentInTrajectory, Attribution
- [ ] Write Alembic migration for full schema (including indexes, constraints)
- [ ] Implement row-level security policies for tenant isolation
- [ ] Build S3/MinIO async client with tenant-namespaced key generation (`{tenant_id}/{trajectory_id}/raw.jsonl`)
- [ ] Write unit tests for models and storage client
- [ ] Verify RLS policies with multi-tenant test scenarios

## 3. Canonical trajectory schema

Goal: Versioned Pydantic schema with JSON serialization, dual storage, and server-side idempotency keys.

- [ ] Define Pydantic v2 models: `TrajectoryStep`, `AgentInfo`, `Outcome`, `Trajectory`
- [ ] Add `schema_version` field (semver string, e.g. `"1.0"`) to `Trajectory` model
- [ ] Distinguish required fields (attribution-critical) from optional enrichment fields
- [ ] Implement version validation: accept known versions, reject unknown with clear error
- [ ] Build JSON serialization/deserialization for API wire format and JSONL serialization for raw S3 storage
- [ ] Implement dual storage strategy: raw payload persisted to S3 (JSONL), parsed canonical form to Postgres metadata — both retrievable per trajectory
- [ ] Implement server-side idempotency key generation (content hash of canonical form)
- [ ] Create golden trajectory fixtures (valid, invalid, multi-agent, single-agent)
- [ ] Write schema validation tests against golden fixtures

## 4. Ingestion API

Goal: Working ingestion and retrieval API that validates, stores, deduplicates, and serves trajectories.

- [ ] Implement `POST /api/v1/trajectories` endpoint (accepts JSON envelope, `application/json`)
- [ ] Request flow: validate schema → compute server-side content hash as idempotency key → check for duplicate → store raw in S3 → write canonical form to Postgres → return response
- [ ] Implement `GET /api/v1/trajectories/:id` endpoint to retrieve trajectory metadata (tenant-scoped)
- [ ] Implement `GET /health` endpoint returning service status (database, Redis, MinIO connectivity). Configure Docker Compose health check to use this endpoint
- [ ] Implement API key authentication middleware
- [ ] Add per-tenant rate limiting
- [ ] Handle duplicate POSTs: return existing trajectory on idempotency key collision (HTTP 200 with existing data)
- [ ] Write integration tests (happy path, duplicate POST, invalid schema, unknown version, rate limit, tenant isolation)
- [ ] Create example JSON trajectory file (`examples/sample-trajectory.json`) for end-to-end testing

## Sequencing notes

- Group 1 (scaffolding) must complete before any other group — it provides the project structure, CI, and local infra.
- Groups 2 and 3 can proceed in parallel — the data model and Pydantic schema are independent until integration.
- Group 4 integrates groups 2 and 3 — it depends on both the storage layer and the schema validation.
- Decide on async session strategy before starting Group 2. Since Celery workers are deferred, async-only is sufficient for this phase — but define models without session coupling for future sync use.
