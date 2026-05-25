# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Oculon is an observability platform that uses LLMs as centralized reward critics to decompose multi-agent outcomes into per-agent contribution scores. It answers: "When a team of AI agents succeeds or fails, which agent was responsible?" Think APM (Datadog/New Relic) but for agentic AI workflows.

**Current state:** Pre-code. Specs and design docs exist in `specs/` and `docs/`. No source code has been written yet. The roadmap (`specs/roadmap.md`) defines a ~16-week solo-developer build plan starting with Phase 0 (Foundation).

## Planned Repository Structure

```
src/oculon/          # Python backend (SDK, API, attribution engine)
tests/               # pytest test suite
dashboard/           # React + TypeScript frontend (Vite)
docker/              # Docker Compose and Dockerfiles
```

## Build & Development Commands (planned)

| Task | Backend | Frontend |
|---|---|---|
| Package manager | `uv` | `npm` / `pnpm` |
| Run dev server | `uvicorn src.oculon.api:app --reload` | `cd dashboard && npm run dev` |
| Lint & format | `ruff check . && ruff format .` | `eslint . && prettier --check .` |
| Type check | `mypy src/` | `tsc --noEmit` |
| Test (all) | `pytest` | `cd dashboard && npx vitest` |
| Test (single) | `pytest tests/path/to/test.py::test_name` | `cd dashboard && npx vitest path/to/test` |
| Migrations | `alembic upgrade head` | N/A |
| Full stack | `docker compose up` | (included in compose) |

## Tech Stack

- **Backend:** Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2.0 + Alembic, Celery + Redis, Anthropic SDK, instructor, OpenTelemetry SDK
- **Frontend:** React 18, TypeScript 5.x, Vite, Tailwind CSS, Recharts, TanStack Table + Query, openapi-fetch + openapi-typescript (generated from FastAPI's OpenAPI spec)
- **Infrastructure:** PostgreSQL 16 (with RLS), Redis 7, S3/MinIO, Docker Compose
- **Auth:** Auth0 or Clerk (OAuth/SSO, JWT validated by FastAPI middleware)

## Architecture

Three-layer pipeline:

1. **Ingestion Layer** — Framework adapters (LangGraph, generic JSONL) serialize agent trajectories to a canonical Pydantic schema and POST to FastAPI. Adapters are thin wrappers; all roads lead to the generic JSONL endpoint.
2. **Attribution Engine** — Celery workers fetch trajectories, call the LLM reward critic (Claude Sonnet for <20 steps, Opus for complex/anomalous), and write per-agent contribution scores. Uses Anthropic Message Batches API for post-hoc analysis.
3. **Presentation Layer** — React dashboard (OpenAPI-generated client), OTel span export, webhook dispatch.

Storage is split: Postgres for metadata/scores, S3 for raw trajectory blobs (`{tenant_id}/{trajectory_id}/raw.jsonl`).

## Architectural Invariants

These are non-negotiable design constraints:

1. **One critic call = one tenant.** A Celery worker must never batch segments from different tenants into the same critic context. Enforce at the worker level.
2. **Idempotent ingestion.** Client-generated idempotency keys (content hash) with unique constraint on `(tenant_id, idempotency_key)`. Duplicate POSTs return existing results.
3. **Canonical schema is versioned.** Every trajectory payload includes `schema_version`. Readers must accept known versions and reject unknown versions with a clear error. Store both canonical and raw payloads.
4. **Framework adapters are thin wrappers.** All adapters serialize to the canonical JSONL schema and POST to the generic ingestion endpoint. No framework-specific logic in the core engine.
5. **Attribution cost < 5% of agent execution cost.** Use Batches API, Sonnet-default/Opus-on-anomaly, prompt caching. Confidence intervals via repeated critic sampling (default N=5) included in cost budget.
6. **Tenant isolation via RLS.** Row-level security in Postgres. S3 keys are tenant-namespaced.

## Critic Scoring Rules

- Positive outcome: scores sum to approximately `outcome_score` (renormalize if needed, log every renormalization).
- Negative outcome: blame allocation; most-negative agent scored closest to -1.0.
- Single-agent: score equals outcome_score, confidence 1.0.
- Mixed outcome: partition into positive/negative phases, score each independently.
- Contribution scores range [-1.0, 1.0], confidence [0, 1].

## Key Specs

- `specs/mission.md` — Vision, audience, scope, guiding principles
- `specs/tech-stack.md` — Full dependency table, deployment topology, constraints
- `specs/roadmap.md` — Phase-by-phase build plan with exit criteria
- `docs/prd.md` — Product requirements, usage scenarios, competitive landscape
- `docs/dev_design.md` — Data model (SQL), canonical schema (Pydantic), API flows, critic prompt
