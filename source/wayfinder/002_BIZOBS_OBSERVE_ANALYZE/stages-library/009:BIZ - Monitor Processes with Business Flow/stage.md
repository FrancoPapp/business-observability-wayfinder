---
name: "009:BIZ - Monitor Processes with Business Flow"
confluencePageId: ""
lastSynced: ""
---

# 009:BIZ - Monitor Processes with Business Flow

## Description

This stage models end-to-end business processes using the Business Flow app. Teams map ordered steps (each a business event) into a flow to measure conversion, drop-off, duration, errors, and revenue across the journey — turning isolated events into a process view.

## Tags

ACTION

## Stage Outcome

Multi-step processes (checkout, onboarding, claims) become measurable with conversion and drop-off per step. Organizations spot where customers abandon and where revenue leaks, with KPIs ready for alerting.

## Stage Outcome Level

Enhanced

## Tasks

1. **Define the process** — list ordered steps and the `event.type` that marks each; pick the shared correlation ID (e.g. `order_id`).
2. **Create the flow** — open the Business Flow app, add a configuration, define steps and their match conditions and correlation key.
3. **Validate steps** — confirm each step shows transit/dropped counts; use the right-panel filters to trace a single correlation ID end to end.
4. **Review KPIs** — read conversion, drop-off, average duration, errors/business exceptions, and revenue per step in the dashboard.
5. **Set anomaly alerts** — select a top KPI, view it over time, and create anomaly-detection alerts; use Problem mode to link IT problems to the affected step.

## Effort & Timeline

**Effort:** 1–2 days | **Timeline:** 1 week

**Rationale:** Simple flows are quick; many steps and correlation keys add complexity.

## Participating Stakeholders

**Observability Team**: Builds flow
**Process/Business Owners**: Define steps and KPIs

## Prerequisites

-   Business events for each step with shared correlation key.
-   Process definition.

## End state

A working Business Flow shows conversion, drop-off, duration, and revenue per step, ready for alerting and optimization.

## Acceptance / KPIs

**Step coverage**: All steps show data
**Insight**: Drop-off points identified

## Risk consideration

**Missing correlation**: Steps don't link without a shared key. *Mitigation*: standardize correlation IDs before modeling.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/business-flow](https://docs.dynatrace.com/docs/observe/business-observability/business-flow)

[https://docs.dynatrace.com/docs/observe/business-observability/business-flow/set-up-business-flow](https://docs.dynatrace.com/docs/observe/business-observability/business-flow/set-up-business-flow)

[https://docs.dynatrace.com/docs/observe/business-observability/business-flow/reported-kpis](https://docs.dynatrace.com/docs/observe/business-observability/business-flow/reported-kpis)

## Best Practices Links

\[Links to the CoE best practices content\]
