# Oculon — Dev Design

Implements [PRD Oculon](../prds/Oculon.md). LLM-powered credit assignment and attribution platform for multi-agent systems.

## Scope & non-goals

**In scope (v1):** Trajectory ingestion from generic JSONL (primary) with LangGraph and CrewAI convenience adapters. LLM reward critic pipeline with per-agent contribution scoring. Anomaly detection and alerting. Attribution dashboard (React). Per-agent cost/contribution correlation. Python SDK. OTel export. Idempotent ingestion. Tenant isolation invariant (one critic call = one tenant).

**Out of scope (v1):** Task-aware credit assignment / TACA (P1 — ship simple per-agent scoring first), counterfactual analysis (P1), predictive mid-execution attribution (P2), agent marketplace ratings (P2), fine-tuned critics (P2), multi-framework correlation (P1), AutoGen adapter (P1), SOC 2 certification (v1.1).

## High-level architecture

```
┌────────────────────────────────────────────────────────────────┐
│                      Oculon Platform                              │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Ingestion Layer                              │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐  │   │
│  │  │LangGraph │  │ CrewAI   │  │ AutoGen  │  │ Generic │  │   │
│  │  │Middleware│  │ Callback │  │ Observer │  │ JSONL   │  │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘  │   │
│  │       └──────────────┴─────────────┴─────────────┘       │   │
│  │                         │                                 │   │
│  │              Canonical Trajectory Schema                  │   │
│  └─────────────────────────┬────────────────────────────────┘   │
│                            │                                     │
│  ┌─────────────────────────▼────────────────────────────────┐   │
│  │              Attribution Engine                           │   │
│  │                                                           │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌─────────────┐   │   │
│  │  │ Task Segment │   │ LLM Reward   │   │ Score       │   │   │
│  │  │ Detector     │──▶│ Critic       │──▶│ Aggregator  │   │   │
│  │  └──────────────┘   │ (Claude/GPT) │   └─────────────┘   │   │
│  │                     └──────────────┘                      │   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                             │                                    │
│  ┌──────────────────────────▼───────────────────────────────┐   │
│  │              Storage Layer                                │   │
│  │  Postgres (metadata, scores)  +  S3 (raw trajectories)   │   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                             │                                    │
│  ┌──────────────────────────▼───────────────────────────────┐   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌─────────────┐   │   │
│  │  │ Dashboard    │   │ Alert Engine │   │ OTel Export │   │   │
│  │  │ (React+tRPC) │   │ (anomaly)    │   │             │   │   │
│  │  └──────────────┘   └──────────────┘   └─────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────┘
```

## Tech stack & rationale

- **Python (3.11+)** — SDK, ingestion adapters, attribution engine. Matches the ecosystem where multi-agent frameworks live.
- **FastAPI + tRPC** — API server for dashboard and webhook ingestion. tRPC for type-safe React ↔ API communication.
- **React + Recharts + TanStack Table** — Attribution dashboard. Recharts for contribution timeseries; TanStack Table for trajectory drill-down.
- **Postgres (+ pgvector)** — Attribution scores, agent metadata, trajectory indices. pgvector for trajectory similarity search.
- **S3 / GCS** — Raw trajectory storage (JSONL blobs).
- **Anthropic SDK** — Primary critic backend (Claude Sonnet for routine, Opus for complex/anomaly cases).
- **Celery + Redis** — Async attribution job queue. Critic calls are expensive; Celery provides retry, rate limiting, and priority queues.
- **OpenTelemetry SDK** — Export attribution spans to existing observability stacks.

## Data model

```sql
CREATE TABLE tenant (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  api_key_hash TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE trajectory (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenant(id),
  idempotency_key TEXT NOT NULL,
  framework TEXT CHECK (framework IN ('langgraph','crewai','autogen','generic')),
  agent_count INT,
  step_count INT,
  outcome_score NUMERIC(5,2),
  outcome_label TEXT,
  ingested_at TIMESTAMPTZ DEFAULT now(),
  raw_s3_key TEXT NOT NULL,
  UNIQUE (tenant_id, idempotency_key)
);

CREATE TABLE agent_in_trajectory (
  id UUID PRIMARY KEY,
  trajectory_id UUID REFERENCES trajectory(id),
  agent_name TEXT NOT NULL,
  agent_role TEXT,
  model TEXT,
  token_count_in BIGINT,
  token_count_out BIGINT,
  cost_usd NUMERIC(10,4),
  tool_calls INT
);

CREATE TABLE attribution (
  id UUID PRIMARY KEY,
  trajectory_id UUID REFERENCES trajectory(id),
  agent_id UUID REFERENCES agent_in_trajectory(id),
  status TEXT CHECK (status IN ('pending','running','completed','failed')) DEFAULT 'pending',
  task_segment TEXT,
  contribution_score NUMERIC(5,4),   -- [-1.0, 1.0]
  confidence NUMERIC(3,2),           -- [0, 1]
  explanation TEXT,
  critic_model TEXT,
  critic_cost_usd NUMERIC(10,4),
  renormalized BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now(),
  computed_at TIMESTAMPTZ
);

CREATE INDEX idx_attribution_trajectory ON attribution(trajectory_id);
CREATE INDEX idx_attribution_agent ON attribution(agent_id);
CREATE INDEX idx_trajectory_tenant ON trajectory(tenant_id);
```

## Canonical trajectory schema

```python
from pydantic import BaseModel

class TrajectoryStep(BaseModel):
    step_index: int
    agent_name: str
    agent_role: str | None
    action_type: str            # "llm_call" | "tool_call" | "message" | "observation"
    content: str
    tool_name: str | None
    tool_input: dict | None
    tool_output: str | None
    tokens_in: int | None
    tokens_out: int | None
    cost_usd: float | None
    timestamp: datetime
    metadata: dict | None

class Trajectory(BaseModel):
    id: UUID
    framework: str
    agents: list[AgentInfo]
    steps: list[TrajectoryStep]
    outcome: Outcome
    metadata: dict | None

class Outcome(BaseModel):
    score: float | None           # task-specific outcome score
    label: str | None             # "success" | "failure" | "partial"
    description: str              # free-text outcome summary
```

## SDK surface

```python
import oculon

# LangGraph integration — add as a node
from oculon.integrations.langgraph import OculonObserver
observer = OculonObserver(api_key="...", project="my-crew")
graph = StateGraph(...)
graph.add_node("oculon", observer.node())  # passthrough node that captures state

# CrewAI integration — add as callback
from oculon.integrations.crewai import OculonCallback
crew = Crew(agents=[...], tasks=[...], callbacks=[OculonCallback(api_key="...")])

# AutoGen integration — add as observer
from oculon.integrations.autogen import OculonObserver
observer = OculonObserver(api_key="...")
groupchat = GroupChat(agents=[...], observers=[observer])

# Generic — wrap any function
@oculon.trace(project="my-pipeline")
def run_agent_team(task: str):
    # ... your multi-agent logic ...
    oculon.log_step(agent="planner", action="llm_call", content=response)
    oculon.log_step(agent="coder", action="tool_call", tool="shell", content=cmd)
    oculon.set_outcome(score=0.85, label="success")
```

## External interfaces

- **PyPI:** `pip install oculon` — SDK + ingestion adapters.
- **REST API:** `POST /trajectories`, `GET /trajectories/:id/attribution`, `GET /agents/:name/scores`.
- **Dashboard:** React SPA at `localhost:8080` (self-hosted) or `app.oculon.dev` (cloud).
- **Webhooks:** POST attribution results to Slack, PagerDuty, or custom endpoints.
- **OTel exporter:** Attribution spans exported to Datadog, Grafana, Honeycomb.

## Key flows

### Flow 1 — Trajectory ingestion and attribution

1. Framework adapter captures agent interactions during execution; buffers locally.
2. On workflow completion, adapter serializes to canonical `Trajectory` schema and POSTs to ingestion API.
3. Ingestion API validates, stores raw JSONL in S3, writes metadata to Postgres.
4. Attribution job enqueued in Celery with priority based on tenant tier.
5. Attribution engine segments trajectory into task phases using heuristics (tool boundaries, goal statements, explicit task markers).
6. LLM reward critic receives each segment with full agent interaction context; produces per-agent contribution scores + explanations.
7. Scores aggregated across segments; weighted by segment importance (outcome-correlated).
8. Attribution results written to Postgres; dashboard updated via WebSocket push.

### Flow 2 — Real-time streaming attribution

1. Framework adapter streams steps to ingestion API as they occur (SSE/WebSocket).
2. Attribution engine runs on sliding window of recent steps (configurable window: 10-50 steps).
3. Preliminary scores updated live in dashboard.
4. Full attribution runs post-completion as in Flow 1.

### Flow 3 — Anomaly detection and alerting

1. Attribution engine computes rolling agent scores per tenant.
2. When an agent's contribution score drops >2σ below its 7-day mean, anomaly flagged.
3. Alert dispatched via configured channel (Slack, PagerDuty, email).
4. Dashboard highlights anomalous agent with drill-down into contributing trajectories.

## Critic prompt design

The LLM reward critic uses a structured prompt:

```
You are an expert evaluator of multi-agent system performance.

Given the following trajectory segment from a multi-agent workflow:
- Task: {task_description}
- Agents involved: {agent_names_and_roles}
- Outcome: {outcome_score} ({outcome_label})

Trajectory:
{formatted_steps}

For each agent, provide:
1. contribution_score: float in [-1.0, 1.0] where 1.0 = essential positive contribution, 0 = neutral, -1.0 = actively harmful
2. confidence: float in [0, 1]
3. explanation: one sentence explaining the score

Scoring rules by outcome:
- Positive outcome (score > 0): scores must sum to approximately outcome_score (±0.1).
- Negative outcome (score ≤ 0): scores represent blame allocation; most negative agent scored closest to -1.0.
- Single-agent trajectory: score equals outcome_score; confidence 1.0.
- Mixed outcome: partition steps into positive/negative phases; score each phase independently.

If raw scores do not satisfy summation constraints, the aggregator renormalizes and logs the event as a data-quality signal.
Respond in JSON format.
```

Critic uses `instructor` for structured output; Sonnet for routine (<20 steps), Opus for complex (>20 steps or anomalous outcome).

## Concurrency, scaling, performance

- Ingestion API: FastAPI with uvicorn, autoscaled by request rate. Target: 10k trajectories/hour.
- Attribution engine: Celery workers scaled by queue depth. Each worker processes one trajectory at a time (LLM call is the bottleneck). **Invariant: one critic call = one tenant.** Workers must never batch segments from different tenants into the same critic context.
- Post-hoc attribution (Flow 1): use Anthropic Message Batches API for 50% cost reduction and rate-limit relief. Reserve synchronous critic calls for real-time streaming (Flow 2) only.
- Critic parallelism: segments within a trajectory attributed in parallel (max concurrency = 5 per trajectory to avoid rate limits).
- Dashboard queries: Postgres materialized views for aggregation dashboards; refreshed every 5 minutes.
- S3 key layout: `{tenant_id}/{trajectory_id}/raw.jsonl` — tenant-namespaced, never a flat namespace.
- S3 lifecycle: hot (90 days) → Glacier (1 year) → delete.

## Observability

- **Metrics:** `oculon_trajectories_ingested{framework}`, `oculon_attribution_latency_s`, `oculon_critic_cost_usd{model}`, `oculon_anomalies_detected`.
- **Spans:** Per-trajectory attribution pipeline as OTel trace.
- **Logs:** Structured JSON with `trajectory_id`, `tenant_id`, `critic_model`.
- **Dashboard meta:** Track dashboard usage (queries, drill-downs) to prioritize features.

## Security & privacy

- Trajectory data may contain PII or proprietary content. Tenant isolation enforced at DB level (row-level security).
- API authentication via API keys (hashed, scoped per tenant).
- Optional redaction pipeline: regex + NER-based PII stripping before critic analysis.
- Self-hosted deployment option for air-gapped environments.

## Testing & evaluation

- **Critic accuracy:** Benchmark against 500 manually-annotated trajectories (human expert attribution). Target: >80% rank correlation.
- **Adapter fidelity:** Golden trajectories per framework; verify canonical schema round-trip.
- **Load testing:** 10k trajectories/hour sustained with P95 attribution latency <5min.
- **Regression:** Critic prompt changes tested against golden set before deployment.

## Existing implementations

### Official LLM-MCA / LLM-TACA implementation

- **[labicon/LLM-MCA](https://github.com/labicon/LLM-MCA)** — ★2, MIT, created Feb 2025. Official repo from UC Berkeley ICON Lab (Nagpal et al., AAMAS 2025). **Code not yet released** — repo contains only documentation, with implementation marked "Coming Soon" on the project page. Paper benchmarks: Level-Based Foraging, Robotic Warehouse, Spaceworld.

### Research implementations (LLM-based credit assignment)

- **[EIT-EAST-Lab/C3](https://github.com/EIT-EAST-Lab/C3)** — ★29, Python (PyTorch/vLLM/Ray), Apache 2.0, updated May 2026. Contextual Counterfactual Credit Assignment. Most mature open implementation: protocol-level replay, leave-one-out attribution, terminal-only feedback. Math reasoning focus, not traditional MARL environments.
- **[THUNLP-MT/CollabUIAgents](https://github.com/THUNLP-MT/CollabUIAgents)** — ★2, Python, updated Jul 2025. LLM-based credit re-assignment for UI agents. Two-stage: data synthesis + preference-based learning. Partially open-sourced (model weights not released).
- **[bhai114/ccpo](https://github.com/bhai114/ccpo)** — ★1, Python, updated Mar 2026. Counterfactual Credit Policy Optimization. Very early stage.

### Production-grade agent observability tools (correlation, not causal attribution)

- **[langfuse/langfuse](https://github.com/langfuse/langfuse)** — ★27,818, TypeScript, MIT. OTel-based LLM observability. Multi-agent workflow tracing via nested span hierarchies. Per-agent cost/latency, but no credit decomposition or causal attribution.
- **[Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)** — ★9,809, Python, open source (Arize commercial platform). OpenInference traces for LLM calls, tool executions, agent reasoning. Framework-agnostic, per-component metrics. No credit assignment.
- **[AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops)** — ★5,576, Python. SDK supporting 400+ LLMs, integrates with CrewAI/AutoGen/LangChain. Time-travel debugging, multi-agent visualization, cost tracking. No causal attribution.
- **LangSmith** (closed source, LangChain) — Deepest LangGraph integration. Per-node state inspection, checkpoint replay. Traces, not attribution.

### Reference collections

- **[xxzcc/Awesome-Credit-Assignment-in-LLM-RL](https://github.com/xxzcc/Awesome-Credit-Assignment-in-LLM-RL)** — ★39, updated May 2026. Catalogs 47 credit assignment methods across Token/Segment/Step-Turn/Multi-Agent granularities. Best living reference for the field.
- **[sanjibanc/agent_prm](https://github.com/sanjibanc/agent_prm)** — ★55, Python. Process reward models for step-level agent reward signals. Could serve as the reward signal backbone in an Oculon pipeline.

### Gap assessment

The official LLM-MCA code is unreleased. C3 is the closest runnable alternative but focuses on math reasoning, not general agent workflows. Production observability tools (Langfuse, Phoenix, AgentOps) provide execution traces and per-agent cost, but none implement causal attribution or credit decomposition. **Oculon would be the first production platform combining LLM-based credit assignment with multi-framework agent observability.**

## Rollout plan

- **M0 (5 wk):** Canonical trajectory schema, generic JSONL ingestion (with idempotency), Postgres + S3 storage (tenant-namespaced), basic LLM critic pipeline with Anthropic Batch API, attribution status tracking.
- **M1 (4 wk):** LangGraph and CrewAI convenience adapters (generic JSONL as primary path), per-agent contribution scoring, anomaly detection and alerting (Slack/PagerDuty).
- **M2 (4 wk):** Dashboard (React + tRPC), per-agent contribution views, cost/ROI correlation, dead-letter reaper for stuck attributions.
- **M3 (3 wk):** OTel export, SDK polish, PyPI release.
- **M4 (4 wk):** Benchmark suite (500 annotated trajectories), documentation, 3 pilot customers, critic accuracy evaluation.
- **M5 (6 wk):** TACA segmentation (P1), AutoGen adapter (P1), streaming attribution, critic prompt caching optimization.

## Open engineering questions

- **Critic model selection:** Sonnet vs Opus cost/quality tradeoff for routine trajectories. Start with Sonnet-default, Opus-on-anomaly; measure accuracy gap.
- **Segment detection:** Heuristic (tool boundaries) vs LLM-based task segmentation. Heuristics are cheaper and deterministic; LLM segmentation is more accurate for unstructured workflows. Start with heuristics; add LLM segmentation as opt-in.
- **Score calibration:** Contribution scores from different critic calls may not be comparable across trajectories. Need a calibration layer — options: percentile normalization per tenant, or reference trajectory anchoring.
- **Real-time vs batch trade-off:** Real-time streaming attribution is valuable but expensive (running critic on partial windows). Consider a hybrid: lightweight heuristic scores in real-time, full critic attribution post-completion.
- **Framework adapter maintenance:** LangGraph, CrewAI, and AutoGen APIs change frequently. Adapters must be convenience wrappers over the generic JSONL path (not first-class integrations). Define an abstract `TrajectoryAdapter` base class; pin and test against 2-3 versions per framework in CI. The generic JSONL ingestion path is the primary integration — framework adapters are optional accelerators.
- **Dead-letter and stuck attributions:** Add a reaper job (cron, every 5 min) that flags `pending` attributions older than 15 min and `running` attributions older than 30 min as `failed`, with automatic retry up to `max_retries=3`.

## Reviewer comments

- The critic prompt constrains scores to "sum to approximately 1.0" for positive outcomes but says nothing about negative-outcome trajectories, mixed-outcome trajectories, or trajectories with a single agent. This will produce incoherent score distributions outside the happy path. Worse, the ±0.1 tolerance on a JSON parse means the aggregator must silently renormalize, which the design does not specify. Define explicit summation rules per outcome class, add a renormalization step in the aggregator, and log every renormalization event as a data-quality signal.

- The design has no idempotency or deduplication on trajectory ingestion. If an adapter retries a POST (network blip, 502, timeout), the same trajectory gets stored twice, attributed twice, and the agent's rolling mean shifts. Add a client-generated idempotency key (hash of trajectory content) with a unique constraint on `trajectory(idempotency_key)`, and return the existing attribution result on duplicate.

- Row-level security isolates Postgres reads, but the critic LLM call is the real cross-tenant surface. Nothing prevents a Celery worker from batching segments from different tenants into the same critic context window for throughput, which leaks proprietary workflow data. Add an explicit architectural invariant: one critic call = one tenant. Enforce it in the worker, not just by convention. Similarly, S3 key layout should be `tenant_id/trajectory_id/...`, not a flat namespace.

- The PRD lists Anthropic prompt caching as a key integration for cost-efficient batch processing, but the dev design never mentions it. At 10k trajectories/hour, critic calls dominate cost. Use the Anthropic Message Batches API for post-hoc attribution (Flow 1) — it halves per-token cost and removes rate-limit pressure from the Celery workers entirely. Reserve synchronous critic calls for Flow 2 (real-time) only.

- Anomaly detection (Flow 3) is listed as P1 in the PRD but is in-scope and fully designed here as if it were P0. Meanwhile, the PRD reviewer explicitly suggested swapping TACA (complex, research-grade) to P1 and anomaly detection to P0. Pick one priority mapping and reconcile the two documents; shipping both TACA and anomaly detection in v1 while also delivering three framework adapters, a dashboard, OTel export, and streaming attribution in 24 weeks is not credible.

- The `attribution` table has no status column, so there is no way to distinguish in-progress, failed, or retried critic evaluations. A Celery task that crashes mid-attribution leaves no trace in the DB — the trajectory silently has no scores. Add `status TEXT CHECK (status IN ('pending','running','completed','failed'))` to `attribution`, write a `pending` row before dispatching the Celery task, and add a dead-letter reaper that flags stuck attributions.

- Framework adapters are the highest-maintenance surface in the system and the design underestimates the cost. LangGraph, CrewAI, and AutoGen have all shipped breaking API changes in the last 6 months. The dev design acknowledges this in "Open questions" but proposes no concrete mitigation. At minimum: pin and test against 2-3 versions per framework in CI, define an adapter interface contract (abstract base class) so adapter internals can change without touching the core, and ship the generic JSONL path as the primary integration with framework adapters as convenience wrappers — not the other way around.
