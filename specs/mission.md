# Oculon Mission

## Vision

Oculon is the first production platform that answers the question: **"When a team of AI agents succeeds or fails, which agent was responsible?"**

It uses LLMs as centralized reward critics to decompose multi-agent outcomes into per-agent contribution scores — bringing causal attribution to agentic AI the way APM tools brought distributed tracing to microservices.

## Audience

- **AI platform engineers** deploying multi-agent workflows (LangGraph, CrewAI, AutoGen) who need per-agent contribution data to optimize team composition.
- **MLOps / AI Ops engineers** responsible for monitoring, debugging, and improving agent fleets in production.
- **Product managers and business stakeholders** who need to justify agent costs by attributing business outcomes to specific agent capabilities.
- **AI safety and alignment teams** who need to trace harmful or unexpected outcomes back to the responsible agent(s).

## Scope

### In scope (v1)

- Trajectory ingestion from generic JSONL (primary path) with a LangGraph convenience adapter.
- LLM reward critic pipeline with per-agent contribution scoring and natural-language explanations.
- Attribution dashboard (React) with per-agent contribution views and cost/ROI correlation.
- OTel-compatible span export for integration with existing observability stacks.
- Python SDK published to PyPI (`pip install oculon`).
- Benchmark suite with 50–100 annotated trajectories for critic accuracy evaluation (expandable post-v1).
- Dashboard user authentication via OAuth/SSO (Auth0 or Clerk).
- Documentation and pilot customer readiness.

### Out of scope (v1)

- CrewAI adapter (P1).
- Task-aware credit assignment / TACA (P1).
- Counterfactual analysis (P1).
- AutoGen adapter (P1).
- Streaming real-time attribution (P1).
- WebSocket live dashboard updates (P1).
- Anomaly detection and alerting — Slack, PagerDuty (P1).
- Predictive mid-execution attribution (P2).
- Agent marketplace ratings (P2).
- Fine-tuned critics (P2).
- SOC 2 certification (v1.1).

## Guiding Principles

### 1. Integration-first

Oculon instruments, it does not replace. Teams must be able to add attribution to an existing multi-agent deployment in under an hour with minimal code changes. The generic JSONL path is the primary integration; framework-specific adapters are convenience wrappers.

### 2. Attribution accuracy over speed-to-market

The LLM critic's scores must be trustworthy enough for teams to make staffing and cost decisions based on them. Ship with confidence intervals derived from repeated critic sampling (default N=5 runs per trajectory), log every renormalization event, and benchmark against human expert judgments. Do not ship features that produce plausible-looking but uncalibrated scores.

### 3. Cost efficiency

Attribution cost must stay below 5% of the original agent execution cost. Use Anthropic Message Batches API for post-hoc analysis, tiered model selection (Sonnet for routine, Opus for anomalies), and prompt caching. Never let the observability layer cost more than the system it observes.

### 4. Open source core

The SDK, ingestion adapters, attribution engine, and dashboard ship as open source (MIT). A commercial cloud offering may follow, but the core product must be fully usable self-hosted. This builds trust, enables community adapters, and starts the data flywheel for future marketplace features.

### 5. Tenant isolation as an invariant

One critic call = one tenant. Trajectory data may contain PII or proprietary workflows. Cross-tenant data leakage is a correctness bug, not a performance concern. Enforce at the worker level, not by convention.
