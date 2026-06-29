---
name: "008:BIZ - Create Custom Metrics"
confluencePageId: ""
lastSynced: ""
---

# 008:BIZ - Create Custom Metrics

## Description

This stage converts business events into custom metrics for efficient, long-retention KPI tracking. Teams build metric extraction (bizevents to metrics in OpenPipeline or scheduled DQL) to aggregate revenue, conversions, and counts as timeseries usable in SLOs, dashboards, and anomaly detection.

## Tags

ACTION

## Stage Outcome

Business KPIs become cheap, fast, long-lived metrics. Organizations get sub-second dashboards and reliable SLI inputs without scanning raw events, lowering cost and improving alerting accuracy.

## Stage Outcome Level

Enhanced

## Tasks

1. **Define KPIs & dimensions** — choose measures (revenue, conversions, counts) and low-cardinality split dimensions (region, product, status).
2. **Add metric extraction** — Settings → OpenPipeline → Business events → add a Metric extraction processor with matching condition, measure field, and dimensions.
3. **Control cardinality** — keep dimensions bounded (top-X, no IDs/emails) to avoid cost and cardinality blowup.
4. **Validate accuracy** — compare the metric to raw aggregates, e.g. `fetch bizevents | filter event.type=="<type>" | makeTimeseries sum(amount*price), interval:5m` vs the extracted metric in Data explorer.
5. **Wire to SLOs/dashboards** — confirm the metric is selectable as an SLI/dashboard input and trends correctly.

## Effort & Timeline

**Effort:** 1–2 days | **Timeline:** 1 week

**Rationale:** Few KPIs are fast; many dimensions and cardinality tuning extend effort.

## Participating Stakeholders

**Observability Team**: Builds metrics
**Business/SRE**: Define KPIs

## Prerequisites

-   Validated business events.
-   Naming and dimensionality standards.

## End state

Custom metrics aggregate key KPIs with controlled cardinality, validated against raw data, feeding dashboards and SLOs.

## Acceptance / KPIs

**Coverage**: Critical KPIs have metrics
**Accuracy**: Metric matches raw aggregates

## Risk consideration

**Cardinality/cost**: High-cardinality dimensions spike cost. *Mitigation*: top-X grouping, limit dimensions, monitor.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-event-processing](https://docs.dynatrace.com/docs/observe/business-observability/bo-event-processing)

[https://docs.dynatrace.com/docs/observe/business-observability/bo-analysis](https://docs.dynatrace.com/docs/observe/business-observability/bo-analysis)

## Best Practices Links

\[Links to the CoE best practices content\]
