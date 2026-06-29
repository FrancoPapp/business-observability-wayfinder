---
name: "004:BIZ - Data Extraction from Spans"
confluencePageId: ""
lastSynced: ""
---

# 004:BIZ - Data Extraction from Spans

## Description

This stage extracts business events from distributed tracing data — both OneAgent spans and OpenTelemetry traces land in the Spans pipeline. Teams add a Business Event processor matching on service, endpoint, and span attributes to convert request-level signals (checkout completed, payment authorized) into `bizevents`.

## Tags

SETUP

## Stage Outcome

Service-level transactions become business events without code changes, leveraging existing tracing. Organizations get high-fidelity, low-latency business signals tied directly to service topology and trace context.

## Stage Outcome Level

Foundational

## Tasks

1. **Find relevant spans** — `fetch spans | filter matchesValue(dt.service.name, "...") and matchesValue(endpoint.name, "/api/checkout")`.
2. **Add extraction** — Settings → OpenPipeline → Spans, add a Business Event processor with matching condition, `event.type`, `event.provider`, field extraction.
3. **Verify routing** — confirm Dynamic routing and Distribution > 0%.
4. **Validate** — `fetch bizevents | filter event.type == "astroshop.checkout.completed"`.
5. **Enrich** — DPL processor on Business Events pipeline for shaping.

## Effort & Timeline

**Effort:** 0.5–1 day | **Timeline:** 2–5 days

**Rationale:** Matching on service/endpoint is straightforward; multiple endpoints and OTel attribute variance add iteration.

## Participating Stakeholders

**Platform/Observability Team**: Pipeline configuration
**Service Owners**: Confirm endpoint semantics

## Prerequisites

-   Spans or OTel traces ingested in Grail.
-   Sample service/endpoint identifiers.
-   OpenPipeline edit permissions.

## End state

Span-derived business events flow with trace context; matching is precise; events validated and enriched.

## Acceptance / KPIs

**Precision**: Only target endpoints emit events
**Fidelity**: Span attributes mapped correctly

## Risk consideration

**Broad service match**: Over-broad filters create noise. *Mitigation*: combine service + endpoint conditions, validate first.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-logs-and-spans](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-logs-and-spans)

## Best Practices Links

\[Links to the CoE best practices content\]
