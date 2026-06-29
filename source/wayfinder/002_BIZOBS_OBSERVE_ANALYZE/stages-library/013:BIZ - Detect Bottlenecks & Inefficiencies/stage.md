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

1. **Measure step conversion** — read transit/dropped per step in Business Flow to find the largest drop-offs.
2. **Profile durations** — locate slow steps via percentiles, e.g. `summarize p90=percentile(duration,90), by:{step}`.
3. **Quantify leakage** — estimate lost value, e.g. `sum(amount*price)` on dropped vs. completed paths.
4. **Correlate causes** — use Problem mode to link drop-offs to errors, services, or regions.
5. **Prioritize** — rank fixes by quantified business impact and feed into anomaly detection/automation.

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

[https://docs.dynatrace.com/docs/observe/business-observability/business-flow](https://docs.dynatrace.com/docs/observe/business-observability/business-flow)

[https://docs.dynatrace.com/docs/observe/business-observability/business-flow/reported-kpis](https://docs.dynatrace.com/docs/observe/business-observability/business-flow/reported-kpis)

## Best Practices Links

\[Links to the CoE best practices content\]
