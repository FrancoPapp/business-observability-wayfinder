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

1. **Define audience KPIs** — pick the revenue, conversion, and process metrics that matter to each viewer group.
2. **Build tiles** — add DQL tiles on metrics first (cheap, fast) and `bizevents` only when raw detail is needed; choose single-value, line, or categorical charts.
3. **Add variables** — define filters for region/product/time so one dashboard serves many cuts.
4. **Validate** — confirm tile numbers match Notebook source queries.
5. **Share & iterate** — distribute, gather feedback, and use Open with to hand tiles to Notebooks for deeper analysis.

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

[https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks/dashboards-new](https://docs.dynatrace.com/docs/analyze-explore-automate/dashboards-and-notebooks/dashboards-new)

[https://docs.dynatrace.com/docs/observe/business-observability/bo-analysis](https://docs.dynatrace.com/docs/observe/business-observability/bo-analysis)

## Best Practices Links

\[Links to the CoE best practices content\]
