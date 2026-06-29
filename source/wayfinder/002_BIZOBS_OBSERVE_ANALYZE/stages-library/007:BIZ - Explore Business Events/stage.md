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

1. **Inventory providers/types** — `fetch bizevents | summarize count(), by:{event.provider, event.type}` to see all sources and their volume.
2. **Inspect samples** — `fetch bizevents | filter event.type == "<type>" | sort timestamp desc | limit 20` and expand records to review the full payload.
3. **Check completeness** — `summarize total=count(), withAmount=countIf(isNotNull(amount))` per type to find sparse/null business fields and confirm types.
4. **Confirm freshness & volume** — `makeTimeseries count(), interval:1h, from:now()-24h` and compare to expected business throughput; flag gaps.
5. **Validate KPI math** — sanity-check a key measure, e.g. `summarize revenue=sum(amount*price)`, against a known number.
6. **Document schema** — record providers, `event.type`s, fields/types, correlation IDs, and units for downstream reuse.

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

[https://docs.dynatrace.com/docs/observe/business-observability/bo-analysis](https://docs.dynatrace.com/docs/observe/business-observability/bo-analysis)

[https://docs.dynatrace.com/docs/observe/business-observability/bo-basic-concepts](https://docs.dynatrace.com/docs/observe/business-observability/bo-basic-concepts)

## Best Practices Links

\[Links to the CoE best practices content\]
