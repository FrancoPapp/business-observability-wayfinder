---
name: "005:BIZ - Data Extraction via Extension or Workflow"
confluencePageId: ""
lastSynced: ""
---

# 005:BIZ - Data Extraction via Extension or Workflow

## Description

This stage generates business events from automation and integrations for data at rest or in external systems. A SQL data source extension queries databases on a schedule via a JDBC connector and routes results into Grail, while Workflows use the "Ingest business event" action to emit events from JSON (e.g. a prior API step) or a DQL query on schedule or trigger. This closes coverage for business data OneAgent can't reach — databases, ERPs, third-party APIs.

## Tags

SETUP

## Stage Outcome

Business data that lives outside the instrumented stack — batch jobs, ERP records, third-party APIs — becomes observable as business events. Organizations close coverage gaps for systems OneAgent can't reach and automate periodic business KPI collection.

## Stage Outcome Level

Enhanced

## Tasks

1. **Pick the mechanism** — SQL extension for polling databases at rest; Workflow action for event-driven/scheduled emission.
2. **Build the SQL extension** — declare a `jdbc` connector and `SELECT` queries (read-only DB user), set `interval`/`schedule`, map columns to dimensions/metrics, upload the JDBC driver to the ActiveGate.
3. **Or build the Workflow** — add an "Ingest business event" action sourced from JSON or DQL; set default `event.provider`, `event.type`, `event.category`; chain after an HTTP/Execute-DQL step using `{{ result("step") | to_json }}`.
4. **Validate** — `fetch bizevents | filter event.provider == "<workflow/extension>"`.
5. **Operationalize** — set retries, error handling, monitoring; grant `storage:events:write` to the workflow actor.

## Effort & Timeline

**Effort:** 1–3 days | **Timeline:** 1–2 weeks

**Rationale:** A single workflow is quick; extensions and external auth/mapping plus scheduling and error handling extend the timeline.

## Participating Stakeholders

**Platform/Observability Team**: Builds workflow/extension
**System Owners**: Provide source access and schemas

## Prerequisites

-   Workflows access (`storage:events:write`) or extension framework knowledge.
-   Read-only DB user and JDBC driver on the ActiveGate; or API connectivity for workflows.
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

[https://docs.dynatrace.com/docs/ingest-from/extensions/develop-your-extensions/data-sources/sql/sql-reference](https://docs.dynatrace.com/docs/ingest-from/extensions/develop-your-extensions/data-sources/sql/sql-reference)

[https://www.dynatrace.com/news/blog/extend-business-observability-extract-business-events-from-online-databases-1/](https://www.dynatrace.com/news/blog/extend-business-observability-extract-business-events-from-online-databases-1/)

## Best Practices Links

\[Links to the CoE best practices content\]
