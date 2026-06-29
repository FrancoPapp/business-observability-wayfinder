---
name: "000:BIZ - Plan Business Data Capture & Extraction"
confluencePageId: ""
lastSynced: ""
---

# 000:BIZ - Plan Business Data Capture & Extraction

## Description

This stage decides how business data enters Dynatrace before any capture is built. Teams identify the business processes to observe, map the KPIs and events those processes emit, and choose the right capture or extraction method per source: OneAgent BizEvents, log extraction, RUM, spans, extensions/workflows, or direct API/SDK ingest. The output is a prioritized source-and-method plan with naming conventions, so downstream capture stages (001–006) execute consistently rather than ad hoc.

## Tags

SETUP

## Stage Outcome

Organizations have a clear, prioritized map of which business processes to observe, what events/KPIs each emits, and the chosen capture method per source. Standardized `event.provider` / `event.type` conventions and required fields are agreed up front, ensuring captured data is consistent, queryable together, and ready for metrics, flows, and dashboards.

## Stage Outcome Level

Foundational

## Tasks

1. **Inventory business processes** — list the journeys to observe (checkout, onboarding, claims) and the business KPIs each must report.
2. **Map events to sources** — for each KPI, identify where the data already lives (request traffic, logs, frontend, spans, external systems).
3. **Choose a capture method per source** — OneAgent BizEvents (001), logs (002), RUM (003), spans (004), extension/workflow (005), or API/SDK (006); prefer methods reusing existing data over new code.
4. **Define schema & naming** — agree `event.provider`, `event.type`, required fields, units, and correlation IDs so journeys stay queryable together.
5. **Prioritize & sequence** — rank sources by business value and effort; pilot one high-value journey, then scale via stage 011.
6. **Plan governance** — define ownership, validation criteria, and cost guardrails (volume, retention) for ingested business events.

## Effort & Timeline

**Effort:** 1–3 days | **Timeline:** 1–2 weeks

**Rationale:** A single pilot journey can be planned in a day. Effort scales with number of processes, stakeholder alignment on KPIs, and schema governance across teams.

## Participating Stakeholders

**Observability Team**: Method selection, conventions, governance
**Business/Process Owners**: Define journeys and KPIs
**App/Integration Devs**: Confirm where data lives and feasibility

## Prerequisites

-   Defined business processes and target KPIs.
-   Inventory of candidate data sources (OneAgent coverage, logs, RUM, spans, external systems).
-   Authority to set naming conventions and cost guardrails.

## End state

A prioritized source-and-method plan exists with agreed naming conventions, required fields, and a pilot journey selected. Each downstream capture stage (001–006) has clear inputs to execute consistently.

## Acceptance / KPIs

**Coverage plan**: Every target KPI mapped to a source and capture method
**Convention readiness**: `event.provider`/`event.type` and required fields documented

## Risk consideration

**Fragmentation / sprawl**: Ad hoc capture without conventions fragments data and inflates cost. *Mitigation*: agree schema, providers, and guardrails before building; pilot before scaling.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-basic-concepts](https://docs.dynatrace.com/docs/observe/business-observability/bo-basic-concepts)

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing)

## Best Practices Links

\[Links to the CoE best practices content\]
