---
name: "012:BIZ - Leverage Dashboards"
confluencePageId: ""
lastSynced: ""
---

# 012:BIZ - Leverage Dashboards

## Description

This stage builds dashboards on business events and metrics to give stakeholders real-time visibility into revenue, conversions, and process health. Teams create tiles with DQL, variables, and visualizations tailored to business audiences.

## Tags

ACTION

## Stage Outcome

Business and IT share a single live view of business KPIs. Organizations enable data-driven decisions with self-serve, refreshable dashboards instead of static reports.

## Stage Outcome Level

Enhanced

## Tasks

1. **Define audience KPIs** — pick metrics that matter to viewers.
2. **Build tiles** — DQL on bizevents/metrics with appropriate charts.
3. **Add variables** — filters for region/product/time.
4. **Validate** — confirm numbers match source data.
5. **Share & iterate** — distribute and refine with stakeholders.

## Effort & Timeline

**Effort:** 1–2 days | **Timeline:** 1 week

**Rationale:** One dashboard is quick; multiple audiences add iteration.

## Participating Stakeholders

**Observability Team**: Builds dashboards
**Business Stakeholders**: Define KPIs

## Prerequisites

-   Validated events/metrics.
-   Dashboard permissions.

## End state

Live business dashboards with validated tiles and filters, adopted by stakeholders.

## Acceptance / KPIs

**Adoption**: Stakeholders use dashboards
**Accuracy**: Tiles match source

## Risk consideration

**Query cost**: Heavy raw-event tiles are slow/costly. *Mitigation*: use metrics, time-bound queries.

## Official Doc Links

[https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-classic/dashboards](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-classic/dashboards)

## Best Practices Links

\[Links to the CoE best practices content\]
