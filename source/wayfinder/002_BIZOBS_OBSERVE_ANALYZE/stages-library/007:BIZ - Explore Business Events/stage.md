---
name: "007:BIZ - Explore Business Events"
confluencePageId: ""
lastSynced: ""
---

# 007:BIZ - Explore Business Events

## Description

This stage validates collected data by exploring business events in a Notebook with DQL. Teams confirm event types, providers, field completeness, volume, and freshness — the essential checkpoint before building metrics, flows, dashboards, or alerts on top of the data.

## Tags

ACTION

## Stage Outcome

Teams trust their business data. Every downstream artifact is built on validated, well-understood events with known schema and volume, preventing wasted effort on broken or partial data.

## Stage Outcome Level

Foundational

## Tasks

1. **List providers/types** — `fetch bizevents | summarize count(), by:{event.provider, event.type}`.
2. **Inspect samples** — `fetch bizevents | filter event.type == "..." | limit 20`.
3. **Check completeness** — verify required fields populated and typed.
4. **Confirm freshness/volume** — trend over last 24h and compare to expectations.
5. **Document the schema** — record fields, types, and providers for reuse.

## Effort & Timeline

**Effort:** 2–4 hours | **Timeline:** 1–2 days

**Rationale:** Single-source validation is quick; many providers and schema documentation add time.

## Participating Stakeholders

**Observability Team**: Runs validation
**Business Owners**: Confirm semantics

## Prerequisites

-   Business events ingested via at least one source.
-   Notebook/DQL access.

## End state

Validated, documented business events with known schema, volume, and freshness, ready for downstream use.

## Acceptance / KPIs

**Schema documented**: Fields/types/providers captured
**Data confidence**: Volume and freshness within expectations

## Risk consideration

**Hidden gaps**: Sparse fields go unnoticed. *Mitigation*: explicit completeness checks before building artifacts.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-basic-concepts](https://docs.dynatrace.com/docs/observe/business-observability/bo-basic-concepts)

## Best Practices Links

\[Links to the CoE best practices content\]
