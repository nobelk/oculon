# Oculon Tech Stack

## Languages

| Layer | Language | Version | Rationale |
|---|---|---|---|
| SDK, API, attribution engine | Python | 3.11+ | Matches the ecosystem where multi-agent frameworks live. Walrus operator, `tomllib`, `ExceptionGroup` support. |
| Dashboard | TypeScript | 5.x | Type-safe React frontend with OpenAPI-generated client. |

## Core Dependencies

### Backend

| Dependency | Role | Why this one |
|---|---|---|
| **FastAPI** | API server (ingestion, attribution queries, webhooks) | Async-native, OpenAPI spec generation, Pydantic integration. |
| **Pydantic v2** | Data validation, canonical trajectory schema | Runtime validation + JSON Schema generation. Enforces trajectory invariants at ingestion boundary. |
| **Celery + Redis** | Async attribution job queue | Retry, rate limiting, priority queues for expensive critic calls. Redis as broker and result backend. |
| **SQLAlchemy 2.0 + Alembic** | ORM and migrations | Async session support, type-safe queries. Alembic for versioned schema migrations. |
| **Anthropic SDK** | Primary LLM critic backend | Claude Sonnet for routine trajectories, Opus for complex/anomalous. Message Batches API for cost reduction. |
| **instructor** | Structured LLM output parsing | Reliable typed attribution scores from critic responses. |
| **OpenTelemetry SDK** | Span export | Attribution data integrates into existing observability stacks (Datadog, Grafana, Honeycomb). |
| **boto3 / google-cloud-storage** | Object storage client | Raw trajectory storage in S3 or GCS. |

### Frontend

| Dependency | Role | Why this one |
|---|---|---|
| **React 18** | Dashboard UI | Component model, ecosystem. |
| **openapi-fetch + openapi-typescript** | Type-safe API client | Generates TypeScript types from FastAPI's OpenAPI spec. End-to-end type safety without a Node intermediary. |
| **TanStack Query** | Server state management | Caching, refetching, optimistic updates for API calls. |
| **Recharts** | Contribution timeseries charts | Composable, React-native charting. |
| **TanStack Table** | Trajectory drill-down tables | Headless, sortable, filterable tables with virtualization. |
| **Tailwind CSS** | Styling | Utility-first, no custom CSS to maintain. |

### Authentication

| Dependency | Role | Why this one |
|---|---|---|
| **Auth0 or Clerk** | Dashboard user auth (OAuth/SSO) | Offloads user management, session handling, and SSO integration. Provides JWT tokens validated by FastAPI middleware. |

### Infrastructure

| Dependency | Role | Why this one |
|---|---|---|
| **PostgreSQL 16** | Metadata, scores, agent data, trajectory indices | Row-level security for tenant isolation. pgvector extension for trajectory similarity (future). |
| **Redis 7** | Celery broker, result backend, caching | Single dependency for queue + cache. |
| **S3 / GCS** | Raw trajectory blob storage | Cost-effective, lifecycle policies (hot 90d, Glacier 1y, delete). |
| **Docker + Docker Compose** | Local development and self-hosted deployment | Single `docker compose up` for the full stack. |

## Deployment

### Local / Self-hosted

Docker Compose with the following services:
- `api` — FastAPI (uvicorn)
- `worker` — Celery worker(s)
- `dashboard` — React SPA (nginx)
- `postgres` — PostgreSQL 16
- `redis` — Redis 7
- `minio` — S3-compatible object storage (local substitute)

### Cloud (AWS, primary)

| Component | AWS Service |
|---|---|
| API + Worker | ECS Fargate or EC2 (autoscaled by queue depth) |
| Dashboard | S3 + CloudFront (static SPA) |
| Database | RDS PostgreSQL |
| Object storage | S3 |
| Queue broker | ElastiCache Redis |
| Secrets | AWS Secrets Manager |

GCP equivalent path (Cloud Run, Cloud SQL, GCS, Memorystore) is supported but not the primary deployment target.

## Technical Constraints

1. **Python 3.11+ required.** No support for 3.10 or earlier.
2. **Anthropic API key required.** The critic pipeline depends on Claude. Other LLM backends (OpenAI, local models) are not in v1 scope but the critic interface should be abstract enough to add them later.
3. **Postgres required.** SQLite is not supported — row-level security and pgvector are Postgres-specific.
4. **Tenant isolation enforced at worker level.** One critic call must never contain data from multiple tenants. This is an architectural invariant, not a configuration option.
5. **Idempotent ingestion.** Client-generated idempotency keys with unique constraints. Duplicate POSTs return existing results.
6. **Framework adapters are thin wrappers.** All adapters serialize to the canonical JSONL schema and POST to the generic ingestion endpoint. No framework-specific logic in the core engine.
7. **Attribution cost < 5% of agent execution cost.** Use Batches API for post-hoc, Sonnet-default with Opus-on-anomaly, prompt caching. Confidence interval computation via repeated sampling (default N=5) is included in the cost budget.
8. **Canonical schema is versioned.** Every trajectory payload includes `schema_version`. Readers must accept any version they understand and reject unknown versions with a clear error. Raw event payloads are stored alongside canonical form for replay/migration.

## Development Tooling

| Tool | Role |
|---|---|
| **uv** | Python package management and virtual environments |
| **Ruff** | Linting and formatting (replaces black + isort + flake8) |
| **pytest** | Testing |
| **mypy** | Static type checking (strict mode) |
| **pre-commit** | Git hooks for lint + type check |
| **Vite** | Frontend dev server and build |
| **Vitest** | Frontend testing |
| **ESLint + Prettier** | Frontend lint and format |
