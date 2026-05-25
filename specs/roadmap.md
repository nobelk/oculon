# Oculon Roadmap

Solo developer, sequential phases. Each phase produces a working, testable artifact. Total v1 timeline: ~16 weeks (narrowed from original 20-week plan by deferring CrewAI adapter, anomaly alerting, and WebSocket updates to post-v1).

---

## Phase 0 — Foundation (5 weeks)

Goal: Ingest trajectories, store them, run a basic critic, see scores in the database.

### 0.1 Project scaffolding (3 days)
- [ ] Repository structure: `src/oculon/`, `tests/`, `dashboard/`, `docker/`
- [ ] `pyproject.toml` with uv, ruff, mypy, pytest configuration
- [ ] Docker Compose: Postgres, Redis, MinIO
- [ ] Alembic setup with initial migration
- [ ] CI: GitHub Actions for lint + type check + test
- [ ] Pre-commit hooks

### 0.2 Data model and storage (4 days)
- [ ] Tenant, trajectory, agent_in_trajectory, attribution tables
- [ ] Row-level security policies for tenant isolation
- [ ] SQLAlchemy 2.0 async models
- [ ] S3/MinIO client for raw trajectory storage (tenant-namespaced keys)
- [ ] Alembic migration for full schema

### 0.3 Canonical trajectory schema (4 days)
- [ ] Pydantic models: `TrajectoryStep`, `AgentInfo`, `Outcome`, `Trajectory`
- [ ] `schema_version` field on every trajectory payload (semver, e.g. `"1.0"`)
- [ ] Define required fields (attribution-critical) vs optional enrichment fields
- [ ] Forward/backward compatibility rules: readers accept known versions, reject unknown with clear error
- [ ] Store both parsed canonical form and original raw event payload for replay/migration
- [ ] JSONL serialization/deserialization
- [ ] Schema validation tests with golden trajectories
- [ ] Idempotency key generation (content hash)

### 0.4 Ingestion API (4 days)
- [ ] `POST /api/v1/trajectories` — validate, store raw in S3, write metadata to Postgres
- [ ] Idempotent ingestion: unique constraint on `(tenant_id, idempotency_key)`, return existing on duplicate
- [ ] API key authentication middleware
- [ ] Rate limiting (per-tenant)
- [ ] Integration tests with sample trajectories

### 0.5 Basic LLM critic pipeline (5 days)
- [ ] Critic prompt with explicit scoring rules (positive, negative, mixed, single-agent outcomes)
- [ ] `instructor` integration for structured JSON output
- [ ] Celery task: fetch trajectory, call critic, write attribution scores
- [ ] Renormalization step in score aggregator (log every renormalization event)
- [ ] Tenant isolation invariant enforced in worker
- [ ] Unit tests with mocked critic responses
- [ ] Integration test with real Anthropic API (Sonnet)

### 0.6 Attribution status tracking (3 days)
- [ ] Status lifecycle: pending → running → completed/failed
- [ ] Write `pending` row before dispatching Celery task
- [ ] Dead-letter reaper: cron job flags stuck attributions (pending >15min, running >30min)
- [ ] Automatic retry up to max_retries=3
- [ ] `GET /api/v1/trajectories/:id/attribution` endpoint

### Phase 0 exit criteria
- Can POST a JSONL trajectory, see it stored in S3 and Postgres, trigger critic attribution, and query per-agent scores via API.

---

## Phase 1 — LangGraph Adapter + Scoring (4 weeks)

Goal: Drop-in instrumentation for LangGraph. Per-agent contribution scoring with confidence intervals via repeated critic sampling.

### 1.1 Abstract adapter interface (2 days)
- [ ] `TrajectoryAdapter` abstract base class
- [ ] Adapter contract: framework events → canonical `Trajectory` schema
- [ ] Adapter registration and discovery

### 1.2 LangGraph adapter (5 days)
- [ ] `OculonObserver` node: passthrough that captures graph state
- [ ] State-to-trajectory mapping (nodes → steps, edges → agent transitions)
- [ ] Buffering and flush-on-completion
- [ ] Tests against LangGraph 0.2.x and 0.3.x
- [ ] Example: instrumented LangGraph workflow (3 lines to add)

### 1.3 Agent identity model (2 days)
- [ ] `agent_definition` table: durable logical agent identity (tenant-scoped, UUID primary key)
- [ ] `agent_instance` table: per-trajectory agent participation, FK to `agent_definition`
- [ ] Agent resolution: match by (tenant_id, agent_name, framework, model) → `agent_definition`
- [ ] Historical queries scoped by tenant, project, and optionally by framework/model/version

### 1.4 Per-agent contribution scoring (4 days)
- [ ] Contribution score aggregation across trajectory segments
- [ ] Confidence interval computation via repeated critic sampling (default N=5)
- [ ] Score distribution: mean, stddev, and 90% CI from N critic runs per trajectory
- [ ] Cost/token correlation per agent
- [ ] `GET /api/v1/agents/:id/scores` — historical contribution scores by agent definition ID
- [ ] Query filters: tenant, project, framework, model version, date range

### 1.5 Tiered critic model selection (2 days)
- [ ] Sonnet for routine trajectories (<20 steps)
- [ ] Opus for complex trajectories (>20 steps or anomalous outcome)
- [ ] Model selection logged per attribution
- [ ] Cost tracking per critic call (including repeated sampling cost)

### 1.6 Batch API integration (3 days)
- [ ] Anthropic Message Batches API for post-hoc attribution (Flow 1)
- [ ] Batch job submission, polling, and result ingestion
- [ ] Batch N repeated critic calls per trajectory for cost efficiency
- [ ] Cost comparison logging (batch vs synchronous)

### Phase 1 exit criteria
- Can instrument a LangGraph workflow with 3 lines of code, run it, and see per-agent contribution scores with confidence intervals (from repeated sampling) via API.

---

## Phase 2 — Dashboard + Auth (4 weeks)

Goal: Visual attribution dashboard with user authentication. Anomaly alerting deferred to post-v1.

### 2.1 Dashboard scaffolding (3 days)
- [ ] Vite + React + TypeScript project in `dashboard/`
- [ ] OpenAPI-generated TypeScript client from FastAPI spec (`openapi-fetch` + `openapi-typescript`)
- [ ] TanStack Query for server state management
- [ ] Tailwind CSS configuration
- [ ] Docker service for dashboard (nginx in production, Vite dev server locally)

### 2.2 Dashboard authentication (4 days)
- [ ] Auth0 or Clerk integration for OAuth/SSO login
- [ ] JWT validation middleware in FastAPI (verify tokens from auth provider)
- [ ] User → tenant membership model (users table, tenant_members join table)
- [ ] Tenant context propagation: extract tenant from JWT claims into DB sessions and worker jobs
- [ ] Protected routes in React (redirect to login if unauthenticated)
- [ ] Session management: token refresh, logout

### 2.3 Trajectory list view (3 days)
- [ ] TanStack Table: trajectory list with sorting, filtering, pagination
- [ ] Columns: timestamp, framework, agent count, outcome, attribution status
- [ ] Tenant-scoped queries (derived from authenticated user's tenant)

### 2.4 Attribution detail view (4 days)
- [ ] Per-trajectory page: agent contribution bar chart, score timeline
- [ ] Drill-down: per-agent explanation text, confidence intervals (from repeated sampling)
- [ ] Trajectory step viewer: scrollable step list with agent highlighting

### 2.5 Agent performance view (4 days)
- [ ] Per-agent contribution scores over time (Recharts timeseries)
- [ ] Cost/ROI correlation: contribution score vs. token cost
- [ ] Agent comparison view: side-by-side score distributions
- [ ] Queries use durable agent definition IDs, not agent names

### 2.6 Dashboard polish (3 days)
- [ ] Dashboard loading states, error handling, empty states
- [ ] Responsive layout
- [ ] Dark mode

### Phase 2 exit criteria
- Web dashboard with OAuth login shows per-agent contribution over time, cost correlation, and trajectory drill-down. All views are tenant-scoped via authenticated user context.

---

## Phase 3 — OTel Export + SDK Polish (3 weeks)

Goal: Publish `pip install oculon` and emit OTel spans.

### 3.1 OTel span export (4 days)
- [ ] Attribution results as OTel spans with standard attributes
- [ ] Configurable exporters (OTLP/gRPC, OTLP/HTTP)
- [ ] Test with Jaeger (local) and Grafana Cloud
- [ ] Documentation: connecting Oculon to Datadog, Grafana, Honeycomb

### 3.2 SDK packaging (3 days)
- [ ] Public API surface: `oculon.trace`, `oculon.log_step`, `oculon.set_outcome`
- [ ] `pip install oculon` with minimal dependencies (SDK only, no server deps)
- [ ] Separate extras: `pip install oculon[langgraph]` (CrewAI extra added post-v1)
- [ ] SDK version pinning and compatibility matrix

### 3.3 Generic tracing decorator (3 days)
- [ ] `@oculon.trace(project="...")` decorator for wrapping arbitrary multi-agent code
- [ ] Context manager API for manual step logging
- [ ] Auto-flush on function exit
- [ ] Thread-safe step collection

### 3.4 Configuration and onboarding (3 days)
- [ ] `oculon.yaml` configuration file (API endpoint, API key, project, alert channels)
- [ ] `oculon init` CLI command for guided setup
- [ ] Environment variable overrides (`OCULON_API_KEY`, `OCULON_ENDPOINT`)
- [ ] Connection health check endpoint

### 3.5 Webhook dispatch (2 days)
- [ ] POST attribution results to configurable webhook URLs
- [ ] Retry with exponential backoff
- [ ] Webhook signature verification (HMAC)

### Phase 3 exit criteria
- SDK installable from PyPI. Users can `pip install oculon`, instrument code with 3 lines, and see attribution spans in Grafana/Datadog.

---

## Phase 4 — Benchmark + Production Readiness (4 weeks)

Goal: Validate critic accuracy, write documentation, prepare for pilot customers.

### 4.1 Benchmark trajectory suite (5 days)
- [ ] 50–100 annotated trajectories across: customer support (4-agent), coding (4-agent), research (3-agent), data pipeline (2-agent)
- [ ] Human expert attribution labels (ground truth)
- [ ] Benchmark runner: compare critic scores (mean of N=5 repeated samples) against ground truth
- [ ] Accuracy metric: rank correlation (target >80%)
- [ ] Baseline comparison: random attribution, equal-split attribution
- [ ] Documented expansion plan for scaling to 500+ trajectories post-v1

### 4.2 Critic prompt tuning (4 days)
- [ ] Systematic prompt variations tested against benchmark
- [ ] Score calibration: percentile normalization per tenant
- [ ] Regression test: prompt changes must not degrade benchmark accuracy
- [ ] Document final prompt with rationale for scoring rules

### 4.3 Load testing (3 days)
- [ ] Locust load test: 10k trajectories/hour sustained ingestion
- [ ] P95 attribution latency measurement (<5 min target)
- [ ] Dashboard query performance: P95 <2s
- [ ] Identify and fix bottlenecks

### 4.4 Documentation (4 days)
- [ ] Quickstart guide: 5-minute setup with Docker Compose
- [ ] SDK reference (auto-generated from docstrings)
- [ ] Framework integration guides: LangGraph, generic JSONL
- [ ] Architecture overview for contributors
- [ ] API reference (OpenAPI spec)

### 4.5 Security hardening (3 days)
- [ ] API key rotation mechanism
- [ ] Optional PII redaction pipeline (regex + NER)
- [ ] S3 encryption at rest
- [ ] Dependency audit (safety, pip-audit)
- [ ] CORS and CSP configuration for dashboard

### 4.6 Deployment packaging (3 days)
- [ ] Production Docker Compose with resource limits, health checks, logging
- [ ] AWS deployment guide (Terraform or CDK templates)
- [ ] Environment-specific configuration (dev, staging, prod)
- [ ] Backup and restore procedures for Postgres

### Phase 4 exit criteria
- Critic accuracy >80% on benchmark. Documentation complete. Docker Compose and AWS deployment paths tested. Ready for pilot customers.

---

## Post-v1 (P1 priorities, not scheduled)

- CrewAI adapter
- Anomaly detection and alerting (Slack, PagerDuty) — segmented baselines by task class, minimum sample guards, robust statistics (median/MAD or EWMA)
- WebSocket push for live attribution updates
- Task-aware credit assignment (TACA)
- Counterfactual analysis ("what without Agent X?")
- AutoGen adapter
- Streaming real-time attribution
- Team composition optimizer
- A/B testing framework for agent configurations
- Multi-framework correlation
- Role-based access control
- Benchmark expansion to 500+ trajectories
