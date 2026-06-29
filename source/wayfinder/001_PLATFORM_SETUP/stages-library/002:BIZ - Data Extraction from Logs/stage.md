---
name: "002:BIZ - Data Extraction from Logs"
confluencePageId: ""
lastSynced: ""
---

# 002:BIZ - Data Extraction from Logs

## Description

This stage turns existing log streams into business events using OpenPipeline. Teams add a Business Event processor in the Logs pipeline's Data extraction stage to isolate business-relevant log records and emit `bizevents`, then enrich and transform them with a DPL processor in the Business Events pipeline.

## Tags

SETUP

## Stage Outcome

Business value already written to logs (order IDs, amounts, statuses) becomes first-class business events without changing applications. Organizations reuse existing log ingestion to unlock business observability and reduce time-to-value on data already in Grail.

## Stage Outcome Level

Foundational

## Tasks

1. **Identify business records in logs** — query `fetch logs | filter matchesPhrase(content, "...")` to find target records and key fields.
2. **Add Business Event extraction** — in Settings → OpenPipeline → Logs, add a Business Event processor with matching condition, `event.type`, `event.provider`, and field extraction.
3. **Verify routing** — confirm Dynamic routing sends logs to the pipeline and Distribution > 0%.
4. **Validate extraction** — query `fetch bizevents | filter event.type == "biz.fromlog.order"`.
5. **Enrich in Processing** — add a DPL processor in the Business Events pipeline to parse and shape fields; validate with DPL Architect.

## Effort & Timeline

**Effort:** 0.5–1 day | **Timeline:** 2–5 days

**Rationale:** A single source pattern is fast; effort grows with log diversity, DPL complexity, and routing verification across multiple pipelines.

## Participating Stakeholders

**Platform/Observability Team**: Configures pipelines and DPL
**App Owners**: Validate semantic field mapping

## Prerequisites

-   Logs already ingested into Grail.
-   Sample records and intended `event.type`/`event.provider`.
-   OpenPipeline edit permissions.

## End state

A logs matching condition extracts business events; a DPL processor normalizes fields; `dt.openpipeline.pipelines` confirms the correct pipeline; events are query-ready.

## Acceptance / KPIs

**Extraction precision**: Only intended records become business events
**Field completeness**: Required fields parsed with correct names and types

## Risk consideration

**Over-broad matching**: A loose condition captures unrelated logs. *Mitigation*: narrow the filter, validate in a Notebook before saving.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-logs-and-spans](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-logs-and-spans)

## Best Practices Links

\[Links to the CoE best practices content\]
