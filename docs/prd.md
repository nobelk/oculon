# Oculon — LLM-Powered Credit Assignment for Multi-Agent Systems

## Problem

As enterprises deploy fleets of AI agents — coding agents, customer service bots, data pipeline orchestrators, research assistants — a critical observability gap emerges: **when an agent team succeeds or fails, no one knows which agent was responsible.** Current multi-agent frameworks provide execution traces (which agent ran, what tools it called) but not **causal attribution** (which agent's contribution actually drove the outcome).

This is the same gap that existed in web services before APM tools (Datadog, New Relic, Dynatrace) solved distributed tracing. But agent systems are harder: agents influence each other through natural language, shared state, and emergent coordination patterns — not structured API calls.

The LLM Credit Assignment paper (AAMAS 2025, Nagpal et al.) demonstrated that LLMs can serve as centralized reward critics, decomposing team-level outcomes into per-agent contributions by treating credit assignment as a sequence analysis problem. Their LLM-TACA extension adds explicit task assignment, far outperforming traditional MARL credit assignment methods. **No production tool exists to bring this capability to deployed agent systems.**

## Target users

- **AI platform teams** deploying multi-agent workflows (CrewAI crews, LangGraph multi-agent graphs, AutoGen teams) who need to understand per-agent contribution to optimize team composition.
- **MLOps / AI Ops engineers** responsible for monitoring, debugging, and improving agent fleets in production.
- **Product managers and business stakeholders** who need to justify agent costs by attributing business outcomes to specific agent capabilities.
- **AI safety and alignment teams** who need to trace harmful or unexpected outcomes back to the responsible agent(s) in a multi-agent pipeline.

## Landscape

| Product / Framework | Approach | Gap |
|---|---|---|
| LangSmith | Execution traces, token/cost per step | No causal attribution — shows *what* happened, not *who* caused the outcome |
| Arize Phoenix | LLM observability, hallucination detection | Single-agent focus; no multi-agent credit decomposition |
| Braintrust | Eval and scoring for LLM apps | Scores whole pipelines, not individual agents within them |
| Weights & Biases (Weave) | Experiment tracking for LLM apps | Logs, no attribution |
| OpenTelemetry + custom | DIY distributed tracing | Requires manual instrumentation; no built-in credit model |
| CrewAI / LangGraph built-in | Per-agent logs, basic metrics | Correlation, not causation; no reward decomposition |

**Gap:** No tool provides automated causal attribution of outcomes to individual agents in a multi-agent system — the equivalent of APM's "root cause analysis" for agentic workflows.

## Core idea

Oculon is an observability and analytics platform that uses LLMs as **centralized reward critics** to automatically decompose multi-agent outcomes into per-agent contribution scores. It ingests agent trajectories (actions, observations, messages, tool calls) from any multi-agent framework, applies credit assignment algorithms, and surfaces actionable attribution dashboards.

The system operates in three modes:
1. **Post-hoc analysis:** Batch processing of completed trajectories to attribute outcomes.
2. **Real-time monitoring:** Streaming credit assignment during live agent execution for early warning.
3. **Prescriptive optimization:** Recommendations for team composition, role assignment, and agent replacement based on historical attribution data.

## Functional requirements

### P0 — Launch (MVP)

- **Trajectory ingestion:** Accept agent trajectories from LangGraph, CrewAI, AutoGen, and generic JSONL format. SDK provides decorators/middleware for automatic capture.
- **LLM reward critic:** Configurable LLM-based critic that analyzes trajectories and assigns per-agent contribution scores (numerical + natural-language explanation).
- **Task-aware credit assignment (TACA):** Decompose global outcomes by task segment, then attribute per-agent contribution within each segment.
- **Attribution dashboard:** Web UI showing per-agent contribution scores over time, with drill-down into specific trajectories.
- **Framework integrations:** Drop-in middleware for LangGraph (as a node), CrewAI (as a callback), and AutoGen (as an observer).
- **Python SDK:** `pip install oculon`. Minimal integration: 3 lines to instrument an existing multi-agent workflow.
- **Cost tracking:** Per-agent token and dollar costs correlated with contribution scores to compute ROI per agent.

### P1 — Production readiness

- **Counterfactual analysis:** "What would have happened without Agent X?" via trajectory perturbation and re-simulation.
- **Anomaly detection:** Alert when an agent's contribution score drops below historical baseline or when a single agent dominates unhealthy proportion of outcomes.
- **Team composition optimizer:** Given historical attribution data, recommend optimal agent team composition for a given task type.
- **A/B testing framework:** Compare agent configurations (models, prompts, tools) with attribution-aware statistical significance tests.
- **Multi-framework correlation:** Correlate attribution data across different orchestration frameworks running in the same organization.
- **Role-based access:** Separate views for engineers (trajectory details), PMs (business outcome attribution), and safety teams (failure attribution).

### P2 — Market leadership

- **Continuous learning critic:** Fine-tune the reward critic on organization-specific outcome definitions and attribution patterns.
- **Predictive attribution:** Predict outcome quality mid-execution based on partial trajectory analysis; enable early intervention.
- **Agent marketplace ratings:** Power agent marketplace trust scores based on verified contribution data across deployments.
- **Regulatory compliance:** Generate auditable attribution reports for regulated industries (finance, healthcare) showing which agent made which decision and why.
- **Cross-organization benchmarking:** Anonymous, aggregated attribution benchmarks across similar agent architectures.

## Non-functional requirements

- Trajectory ingestion throughput: ≥10k trajectories/hour per tenant.
- Dashboard query latency: P95 <2s for attribution visualizations.
- Critic LLM cost per trajectory: ≤$0.05 for standard trajectories (≤50 steps).
- Data retention: 90 days hot, 1 year cold (S3/GCS).
- SOC 2 Type II compliant by v1.1 (trajectory data may contain PII or proprietary content).

## Leveraging existing frameworks and SDKs

Oculon is built to **instrument, not replace** the existing agentic stack:

- **LangSmith / LangGraph:** Oculon consumes LangSmith traces as a data source, adding attribution analysis on top. For LangGraph, Oculon deploys as a subgraph node that observes execution without modifying the workflow.
- **CrewAI:** Oculon provides a `CrewCallback` that hooks into crew execution lifecycle events, capturing per-agent trajectories with zero code changes to existing crews.
- **AutoGen:** Oculon provides an `AutoGenObserver` that attaches to GroupChat and captures message flow for attribution analysis.
- **Anthropic Claude API:** The reward critic runs on Claude Opus/Sonnet for attribution reasoning. Leverages extended thinking for complex multi-agent trajectory analysis and prompt caching for cost-efficient batch processing.
- **OpenTelemetry:** Oculon emits OTel-compatible spans so attribution data integrates into existing observability stacks (Datadog, Grafana, Honeycomb).
- **Pydantic / instructor:** Structured critic outputs ensure reliable, typed attribution scores across different LLM backends.
- **MLflow / W&B:** Attribution metrics can be logged as experiment metadata for agent development workflows.

This integration-first approach means teams can add Oculon to existing agent deployments in under an hour — critical for adoption in organizations that have already invested in an agentic stack.

## Architecture sketch

```
                    ┌──────────────────────────────────────┐
                    │          Oculon Platform                │
                    │                                       │
 Agent Frameworks   │  ┌──────────────┐                    │
 (LangGraph,       ─┼─▶│ Trajectory   │                    │
  CrewAI, AutoGen)  │  │ Ingestion    │                    │
                    │  │ (SDK/webhk)  │                    │
                    │  └──────┬───────┘                    │
                    │         │                            │
                    │         ▼                            │
                    │  ┌──────────────┐  ┌──────────────┐  │
                    │  │ Trajectory   │  │ LLM Reward   │  │
                    │  │ Store        │◀─│ Critic       │  │
                    │  │ (Postgres+S3)│  │ (Claude/GPT) │  │
                    │  └──────┬───────┘  └──────────────┘  │
                    │         │                            │
                    │         ▼                            │
                    │  ┌──────────────┐  ┌──────────────┐  │
                    │  │ Attribution  │  │ Dashboard    │  │
                    │  │ Engine       │──│ (React)      │──┼──▶ Users
                    │  │ (scoring,    │  │              │  │
                    │  │  TACA, CF)   │  └──────────────┘  │
                    │  └──────────────┘                    │
                    │                                       │
                    │  ┌──────────────────────────────┐    │
                    │  │ OTel Exporter + Alert Engine │    │
                    │  └──────────────────────────────┘    │
                    └──────────────────────────────────────┘
```

## Key risks

- **Critic reliability** — The LLM critic is itself an LLM that can hallucinate attributions. Mitigation: ensemble critics, confidence scores, human-in-the-loop calibration for high-stakes domains.
- **Trajectory diversity** — Agent frameworks produce wildly different trace formats. Mitigation: canonical trajectory schema + per-framework adapters; invest heavily in adapter quality.
- **Cost of attribution** — Running a frontier LLM to analyze every trajectory is expensive at scale. Mitigation: tiered analysis (Haiku for routine, Opus for anomalies), caching of attribution patterns, and fine-tuned small critics for common cases (P2).
- **Causal vs. correlational** — True causal attribution in complex agent systems is theoretically hard. Mitigation: position as "best available attribution" with clear confidence intervals; counterfactual analysis (P1) strengthens causal claims.
- **Privacy** — Trajectories may contain sensitive data. Mitigation: on-premise deployment option, data redaction pipelines, SOC 2 compliance.

## Success metrics

- **Adoption:** Integrations with top 3 multi-agent frameworks (LangGraph, CrewAI, AutoGen) at launch. 1,000 GitHub stars in 6 months.
- **Attribution quality:** >80% agreement with human expert attribution judgments on a benchmark set of 500 annotated trajectories.
- **Time to insight:** <5 minutes from trajectory completion to attribution dashboard update.
- **Cost efficiency:** Attribution cost <5% of the original agent execution cost.
- **Customer value:** Pilot customers demonstrate ≥20% improvement in agent team performance after using Oculon optimization recommendations for 30 days.

## Usage scenarios

1. **Debugging a failed customer support escalation:** A 4-agent customer service crew (greeter, researcher, resolver, escalation manager) fails to resolve a complex billing issue. Oculon shows the researcher agent contributed -15% (retrieved wrong account data), directly causing the resolver to propose an incorrect solution. The team fixes the researcher's tool configuration.

2. **Optimizing a coding agent team:** A software engineering crew (planner, coder, reviewer, tester) consistently over-budgets on complex features. Oculon reveals the planner agent contributes only 8% to successful outcomes but consumes 35% of the token budget — the coder agent effectively re-plans during implementation. The team removes the planner for simple tasks, saving 30% cost.

3. **Safety investigation:** An autonomous research agent fleet produces a report with a factual error. Oculon's counterfactual analysis traces the error to a retrieval agent that surfaced an outdated source, not the synthesis agent that was initially blamed. The attribution trail provides auditable evidence for the incident review.

4. **Agent marketplace curation:** A marketplace for AI agents uses Oculon to compute verified "contribution ratings" for listed agents, based on real deployment attribution data across multiple customer environments. Buyers can compare agents by proven impact, not just benchmarks.

## Impact

- **AI platform teams** gain the first purpose-built observability tool for multi-agent systems, reducing debugging time from hours to minutes.
- **Business stakeholders** can finally answer "which agent is worth the cost?" with data-driven attribution, not intuition.
- **The agentic AI ecosystem** matures from "can we build agents?" to "can we manage them?" — Oculon provides the management layer.
- **Safety community** gains a concrete tool for post-incident attribution in multi-agent deployments, advancing responsible AI practices.

---

## Reviewer comments

- The competitive landscape omits Patronus AI (agent evaluation and guardrails), Galileo (LLM observability with agent-level metrics), and AgentOps (session-level agent analytics). More importantly, it omits the simplest competitor: teams building lightweight attribution scripts on top of LangSmith traces using GPT-4o or Claude directly. The PRD should address why a standalone platform beats a 200-line Python script calling the same LLM critic technique, because that is the first objection every prospect will raise.

- The "APM for agentic AI" analogy is compelling but the PRD undersells it. APM succeeded because it became the system of record for production reliability, not because it had pretty dashboards. Oculon should position toward becoming the system of record for agent performance decisions: which agents to deploy, which to retire, which vendor to renew. The Impact section gestures at this but the P0 requirements read more like a visualization tool than a decision engine. Add an explicit P0 requirement for exportable attribution reports or API endpoints that feed into procurement and renewal workflows.

- The P0 scope is overloaded. Task-aware credit assignment (TACA) is a research contribution from the AAMAS paper, not table stakes for an MVP. Ship P0 with simple per-agent contribution scoring and natural-language explanations; promote TACA to P1. Conversely, anomaly detection (currently P1) is arguably more important for first adopters than TACA — production users need alerts before they need sophisticated decomposition methods. Consider swapping them.

- Success metrics mix vanity metrics with value metrics. "1,000 GitHub stars in 6 months" tells you nothing about product-market fit; replace it with weekly active integrations or number of trajectories analyzed per week. The "80% agreement with human expert attribution" metric is good but needs a baseline — what does random or naive attribution score on the same benchmark? Without that, 80% is not interpretable. The "20% improvement in agent team performance" metric is unmeasurable as stated because "agent team performance" is not defined; tie it to a concrete proxy like task success rate, cost per successful outcome, or mean resolution time.

- The agent marketplace ratings feature (P2) is the most differentiated idea in the entire PRD and deserves more attention. If Oculon becomes the source of verified, cross-deployment agent performance data, that is a network-effects moat no competitor can replicate with tracing alone. Consider pulling a lightweight version into P1 — even publishing anonymized contribution distributions per agent type would start building the data asset. This could be the wedge that makes the rest of the product inevitable.

- The risk section does not address the bootstrapping problem. The LLM critic needs to understand what "good" looks like for each customer's domain, but at launch there is no training data. The PRD should describe how the critic is calibrated during onboarding — does the customer label a seed set of trajectories? Does the system infer outcome quality from downstream signals (e.g., CSAT scores, CI pass rates, human approval rates)? Without this, the first experience will feel like guesswork, and enterprise buyers will not trust the attribution scores enough to act on them.

- The usage scenarios would be stronger if Scenario 1 or 2 included a concrete dollar figure or time saved. A VP of Engineering evaluating this product wants to see "Oculon identified $14k/month in wasted agent compute" or "reduced agent debugging from 3 hours to 10 minutes," not percentage contribution scores. The scenarios currently read as demos for an ML audience, not as business cases for a buyer.
