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

1. **Define the process** — list ordered steps and their event types.
2. **Configure the flow** — map each step to a business event and correlation key.
3. **Validate steps** — confirm each step shows data with no gaps.
4. **Review KPIs** — errors, avg. duration, revenue, conversions/fulfillments.
5. **Identify drop-off** — analyze step-to-step conversion.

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

[https://docs.dynatrace.com/docs/observe/business-observability/bo-business-flow](https://docs.dynatrace.com/docs/observe/business-observability/bo-business-flow)

## Best Practices Links

\[Links to the CoE best practices content\]
