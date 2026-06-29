---
name: "003:BIZ - Data Extraction from RUM"
confluencePageId: ""
lastSynced: ""
---

# 003:BIZ - Data Extraction from RUM

## Description

This stage derives business events from Real User Monitoring data. Teams either use the RUM JavaScript API / mobile SDK to emit business events directly, or extract them from existing user events and user sessions via OpenPipeline. This connects frontend user behavior (cart adds, conversions, sign-ups) to business outcomes.

## Tags

SETUP

## Stage Outcome

Frontend interactions become measurable business events tied to real users. Organizations correlate digital experience with revenue and conversion, enabling conversion funnels and end-to-end business flows that start in the browser or mobile app.

## Stage Outcome Level

Foundational

## Tasks

1. **Choose the source** — RUM JS API (`dtrum.sendBusinessEvent`), OneAgent for Mobile/OpenKit, or OpenPipeline extraction from user events/sessions.
2. **Instrument or extract** — add API calls for new events, or add a Business Event processor on the User Events/User Sessions pipeline.
3. **Verify routing** — confirm Dynamic routing and Distribution > 0%.
4. **Validate** — `fetch bizevents | filter event.provider == "<rum-provider>"` and confirm user/session attributes.
5. **Enrich** — apply DPL in the Business Events pipeline for naming and types.

## Effort & Timeline

**Effort:** 1–2 days | **Timeline:** 3–7 days

**Rationale:** Pipeline extraction is fast; JS/SDK instrumentation requires dev coordination and release cycles, increasing timeline.

## Participating Stakeholders

**Platform/Observability Team**: Pipeline and validation
**Frontend/Mobile Devs**: API instrumentation

## Prerequisites

-   RUM enabled for the web/mobile app.
-   For API approach: access to frontend release process.
-   OpenPipeline edit permissions.

## End state

RUM business events flow into Grail with user/session context, ready for conversion analysis and business flows.

## Acceptance / KPIs

**Coverage**: Key user actions emit business events
**Context**: User/session attributes attached correctly

## Risk consideration

**Release dependency**: JS/SDK changes need deploys. *Mitigation*: prefer OpenPipeline extraction where data already exists.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/web-and-mobile-rum](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/web-and-mobile-rum)

## Best Practices Links

\[Links to the CoE best practices content\]
