---
name: "005:BIZ - Data Extraction via Extension or Workflow"
confluencePageId: ""
lastSynced: ""
---

# 005:BIZ - Data Extraction via Extension or Workflow

## Description

This stage generates business events from automation and integrations. Workflows use the "Ingest business event" action to emit events from scheduled or triggered tasks, while extensions pull data from external systems (databases, ERPs, APIs) on a schedule and route it into Grail as business events.

## Tags

SETUP

## Stage Outcome

Business data that lives outside the instrumented stack — batch jobs, ERP records, third-party APIs — becomes observable as business events. Organizations close coverage gaps for systems OneAgent can't reach and automate periodic business KPI collection.

## Stage Outcome Level

Enhanced

## Tasks

1. **Pick the mechanism** — Workflow action for event-driven/scheduled emission, extension for polling external sources.
2. **Build the Workflow** — add an "Ingest business event" action with JSON payload (`event.type`, `event.provider`, fields); trigger on schedule or event.
3. **Or configure an extension** — define the external endpoint, polling, and mapping to bizevents.
4. **Validate** — `fetch bizevents | filter event.provider == "<workflow/extension>"`.
5. **Operationalize** — set retries, error handling, and monitoring on the automation.

## Effort & Timeline

**Effort:** 1–3 days | **Timeline:** 1–2 weeks

**Rationale:** A single workflow is quick; extensions and external auth/mapping plus scheduling and error handling extend the timeline.

## Participating Stakeholders

**Platform/Observability Team**: Builds workflow/extension
**System Owners**: Provide source access and schemas

## Prerequisites

-   Workflows access or extension framework knowledge.
-   Credentials/connectivity to external sources.
-   Defined event schema.

## End state

Automated jobs emit validated business events on schedule; failures are handled and visible.

## Acceptance / KPIs

**Reliability**: Scheduled emissions succeed consistently
**Coverage**: External systems represented as business events

## Risk consideration

**Source coupling/cost**: Frequent polling drives volume and cost. *Mitigation*: tune interval, batch payloads, monitor ingest.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-workflows-overview](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-workflows-overview)

## Best Practices Links

\[Links to the CoE best practices content\]
