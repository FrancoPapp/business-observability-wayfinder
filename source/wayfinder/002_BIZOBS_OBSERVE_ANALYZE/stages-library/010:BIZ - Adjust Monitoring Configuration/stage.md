---
name: "010:BIZ - Adjust Monitoring Configuration"
confluencePageId: ""
lastSynced: ""
---

# 010:BIZ - Adjust Monitoring Configuration

## Description

This stage refines existing business-event configuration based on validation findings. Teams tune capture rules, OpenPipeline matching conditions and DPL, routing, and buckets/retention to fix gaps, duplicates, or cost issues uncovered during exploration.

## Tags

ACTION

## Stage Outcome

Configuration becomes accurate and cost-efficient: no duplicates, correct fields, proper routing, and right-sized retention. Organizations stabilize data quality before scaling.

## Stage Outcome Level

Enhanced

## Tasks

1. **Tighten matching** — narrow over-broad pipeline conditions (service + endpoint, exact `matchesPhrase`) to exclude noise.
2. **Fix DPL/fields** — correct parsing, names, and types in the DPL processor; validate with DPL Architect.
3. **Resolve duplicates** — disable redundant sensors/rules so the same event isn't extracted twice across pipelines.
4. **Verify routing** — confirm dynamic routing sends events to the right pipeline (Distribution > 0%) via `dt.openpipeline.pipelines`.
5. **Right-size retention & metrics** — set bucket retention and add/trim metric extraction to balance cost vs. need.

## Effort & Timeline

**Effort:** 0.5–2 days | **Timeline:** 3–5 days

**Rationale:** Targeted fixes are quick; multi-pipeline reconciliation takes longer.

## Participating Stakeholders

**Observability Team**: Adjusts config
**Business Owners**: Confirm semantics

## Prerequisites

-   Validation findings from Explore stage.
-   OpenPipeline/OneAgent edit permissions.

## End state

Tuned configuration with precise extraction, correct routing, no duplicates, and appropriate retention.

## Acceptance / KPIs

**Quality**: No duplicates, correct fields
**Cost**: Retention matches need

## Risk consideration

**Change impact**: Edits can break feeds. *Mitigation*: validate in pre-prod, monitor distribution post-change.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-event-processing](https://docs.dynatrace.com/docs/observe/business-observability/bo-event-processing)

[https://docs.dynatrace.com/docs/platform/openpipeline](https://docs.dynatrace.com/docs/platform/openpipeline)

## Best Practices Links

\[Links to the CoE best practices content\]
