---
name: "003:BIZ - Data Extraction from RUM"
confluencePageId: ""
lastSynced: ""
---

# 003:BIZ - Data Extraction from RUM

## Description

This stage extracts business events from Real User Monitoring data — user actions, user events, and user sessions land in the RUM pipeline. Teams add a Business Event processor matching on application, action, and user attributes to convert frontend interactions (cart adds, conversions, sign-ups) into `bizevents`, connecting user behavior to business outcomes without changing application code.

## Tags

SETUP

## Stage Outcome

Frontend interactions become measurable business events tied to real users, leveraging existing RUM data. Organizations correlate digital experience with revenue and conversion, enabling conversion funnels and end-to-end business flows that start in the browser or mobile app.

## Stage Outcome Level

Foundational

## Tasks

1. **Find relevant user events** — `fetch dt.rum.user_events | filter matchesValue(application, "...") and matchesValue(action.name, "checkout")` to find target actions and key fields.
2. **Add extraction** — Settings → OpenPipeline → User Events/User Sessions, add a Business Event processor with matching condition, `event.type`, `event.provider`, field extraction.
3. **Verify routing** — confirm Dynamic routing and Distribution > 0%.
4. **Validate** — `fetch bizevents | filter event.provider == "<rum-provider>"` and confirm user/session attributes.
5. **Enrich** — DPL processor on Business Events pipeline for naming and types.

## Effort & Timeline

**Effort:** 0.5–1 day | **Timeline:** 2–5 days

**Rationale:** Matching on application/action is straightforward; multiple actions and attribute variance across web/mobile add iteration.

## Participating Stakeholders

**Platform/Observability Team**: Pipeline configuration
**Frontend/Mobile Owners**: Confirm action semantics

## Prerequisites

-   RUM enabled for the web/mobile app with user events/sessions in Grail.
-   Sample application/action identifiers.
-   OpenPipeline edit permissions.

## End state

RUM-derived business events flow with user/session context; matching is precise; events validated and enriched, ready for conversion analysis and business flows.

## Acceptance / KPIs

**Coverage**: Key user actions emit business events
**Context**: User/session attributes attached correctly

## Risk consideration

**Broad application match**: Over-broad filters create noise. *Mitigation*: combine application + action conditions, validate first.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-logs-and-spans](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-logs-and-spans)

## Best Practices Links

\[Links to the CoE best practices content\]
