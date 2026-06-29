---
name: "011:BIZ - Expand Instrumentation"
confluencePageId: ""
lastSynced: ""
---

# 011:BIZ - Expand Instrumentation

## Description

This stage broadens coverage by adding new sources, endpoints, and processes once the first business events are validated. Teams replicate proven extraction patterns across more applications and journeys to grow business observability footprint.

## Tags

ACTION

## Stage Outcome

Business observability scales beyond a pilot to more teams and processes. Organizations achieve consistent coverage with standardized providers, types, and conventions.

## Stage Outcome Level

Advanced

## Tasks

1. **Prioritize gaps** — rank high-value processes not yet covered by revenue/risk; agree pilot-to-scale order.
2. **Replicate patterns** — reuse proven capture method (OneAgent BizEvents, logs, RUM, spans, API/SDK) and clone OpenPipeline templates for new sources.
3. **Standardize naming** — enforce `event.provider`/`event.type` conventions and required fields so journeys stay queryable together.
4. **Validate each addition** — run the 007 explore checks on every new source before sign-off.
5. **Track coverage** — keep an inventory of instrumented journeys, owners, and capture method.

## Effort & Timeline

**Effort:** 3–5 days | **Timeline:** 2–4 weeks

**Rationale:** Scales with number of teams/processes and coordination overhead.

## Participating Stakeholders

**Observability Team**: Templates and rollout
**App/Process Owners**: Provide sources

## Prerequisites

-   Validated initial sources.
-   Naming conventions documented.

## End state

Coverage expands across processes with consistent conventions and validated data.

## Acceptance / KPIs

**Footprint**: New journeys instrumented
**Consistency**: Conventions enforced

## Risk consideration

**Sprawl**: Inconsistent naming fragments data. *Mitigation*: governance and templates.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing)

[https://docs.dynatrace.com/docs/observe/business-observability/bo-event-processing](https://docs.dynatrace.com/docs/observe/business-observability/bo-event-processing)

## Best Practices Links

\[Links to the CoE best practices content\]
