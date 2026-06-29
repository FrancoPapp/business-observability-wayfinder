---
name: "006:BIZ - Ingest Data via API"
confluencePageId: ""
lastSynced: ""
---

# 006:BIZ - Ingest Data via API

## Description

This stage ingests business events directly from external systems via the Business Events REST endpoint. Source systems POST JSON to `/api/v2/bizevents/ingest` (Cloud Classic) or `/platform/classic/environment-api/v2/bizevents/ingest`, with CloudEvents fields, enabling any application or platform to send business data straight into Grail. As a second option, applications can emit events programmatically through the Dynatrace SDK `businessEventsClient.ingest()` (`@dynatrace-sdk/client-classic-environment-v2`), or frontends via the RUM JS API (`dtrum.sendBusinessEvent`) / OneAgent for Mobile, when the data does not yet exist in any pipeline.

## Tags

SETUP

## Stage Outcome

Any system capable of HTTP can deliver business events to Dynatrace, giving the broadest reach for business observability. Organizations own the schema and timing, ideal for custom apps, middleware, and platforms outside OneAgent coverage.

## Stage Outcome Level

Foundational

## Tasks

1. **Create an ingest token** — generate an access token with `storage:events:write` (or `openpipeline:bizevents:ingest`) scope.
2. **Build the payload** — JSON with `event.type`, `event.provider`, timestamp, and business fields (CloudEvents-compatible); keep each request under 5 MiB.
3. **POST to the endpoint** — send with `Content-Type: application/cloudevent+json` or `application/json`.
4. **Or emit via SDK** — for new events not in any pipeline, use the Dynatrace SDK `businessEventsClient.ingest()`, the RUM JS API (`dtrum.sendBusinessEvent`), or OneAgent for Mobile.
5. **Validate** — `fetch bizevents | filter event.provider == "<api-provider>"`.
6. **Harden** — rotate tokens, batch where possible, handle backpressure and retries.

## Effort & Timeline

**Effort:** 0.5–2 days | **Timeline:** 3–7 days

**Rationale:** A single integration is quick; multiple producers, auth management, and schema governance add time.

## Participating Stakeholders

**Platform/Observability Team**: Tokens, validation, governance
**Integration Devs**: Implement the producer
**Frontend/Mobile Devs**: Implement SDK instrumentation for new events

## Prerequisites

-   API access token with ingest scope.
-   Producer system able to POST JSON.
-   Defined event schema and providers.

## End state

External systems reliably POST business events; tokens scoped and rotated; payloads validated and queryable.

## Acceptance / KPIs

**Delivery success**: 2xx rate near 100%
**Schema conformance**: Required fields present; payloads under 5 MiB

## Risk consideration

**Token exposure / volume**: Leaked tokens or unbounded sends raise risk and cost. *Mitigation*: least-privilege scope, rate limit, monitor ingest volume.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-external-sources](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-external-sources)

## Best Practices Links

\[Links to the CoE best practices content\]
