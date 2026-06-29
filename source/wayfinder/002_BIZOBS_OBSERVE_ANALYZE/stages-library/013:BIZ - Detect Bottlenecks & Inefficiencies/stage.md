---
name: "013:BIZ - Detect Bottlenecks & Inefficiencies"
confluencePageId: ""
lastSynced: ""
---

# 013:BIZ - Detect Bottlenecks & Inefficiencies

## Description

This stage analyzes business flows and events to find process bottlenecks, drop-offs, slow steps, and revenue leakage. Teams use Business Flow analytics and DQL to quantify where time, conversions, or value are lost and prioritize improvements.

## Tags

ACTION

## Stage Outcome

Organizations move from monitoring to optimization — pinpointing the steps that cost the most conversions or time, with quantified impact to drive fixes.

## Stage Outcome Level

Advanced

## Tasks

1. **Measure step conversion** — find largest drop-offs in the flow.
2. **Profile durations** — locate slow steps via percentiles.
3. **Quantify leakage** — estimate lost revenue/conversions.
4. **Correlate causes** — link to errors, services, or regions.
5. **Prioritize** — rank fixes by business impact.

## Effort & Timeline

**Effort:** 2–4 days | **Timeline:** 1–2 weeks

**Rationale:** Single flow analysis is quick; cross-process correlation extends effort.

## Participating Stakeholders

**Observability/SRE**: Analysis
**Business Owners**: Validate impact

## Prerequisites

-   Working business flows and metrics.
-   Defined KPIs.

## End state

Bottlenecks and leakage quantified and ranked, feeding automation and anomaly detection.

## Acceptance / KPIs

**Insight**: Top bottlenecks identified
**Impact**: Improvements quantified

## Risk consideration

**Mis-attribution**: Confusing symptom vs. cause. *Mitigation*: correlate with traces/services before acting.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-business-flow](https://docs.dynatrace.com/docs/observe/business-observability/bo-business-flow)

## Best Practices Links

\[Links to the CoE best practices content\]
