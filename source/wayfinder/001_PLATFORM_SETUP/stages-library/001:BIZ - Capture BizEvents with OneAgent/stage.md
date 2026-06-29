---
name: "001:BIZ - Capture BizEvents with OneAgent"
confluencePageId: ""
lastSynced: ""
---

# 001:BIZ - Capture BizEvents with OneAgent

## Description

This stage enables organizations to capture business events directly from monitored HTTP requests using OneAgent capture rules — no code change required. Teams configure capture rules that extract business-relevant data (order value, customer tier, transaction status) from request and response payloads, headers, and parameters, transforming raw application traffic into structured `bizevents` in Grail.

## Tags

SETUP

## Stage Outcome

Business events flow into Grail from full-stack instrumented applications without any application code change. Organizations gain a low-effort, high-coverage path to business observability that reuses existing OneAgent deployment. Key business transactions become queryable, dashboardable, and alertable within minutes of enabling a rule.

## Stage Outcome Level

Foundational

## Tasks

1. **Confirm technology support** — verify the target technology is on the supported list and the host runs Full Stack mode with a recent OneAgent module.
2. **Enable the Business Events sensors** — turn on sensors at environment or process-group level via OneAgent features, then restart affected processes.
3. **Create a capture rule** — define the trigger (request path/host), source (request/response body, header, parameter), and the `event.type` / `event.provider` plus extracted data fields.
4. **Restart and validate** — restart the process group instance and confirm events arrive with `fetch bizevents | filter event.provider == "<provider>"`.
5. **Guard against duplicates** — confirm only one sensor (web server vs. app technology) captures each request to avoid double events.

## Effort & Timeline

**Effort:** 0.5–1 day | **Timeline:** 2–4 days

**Rationale:** A single rule for one technology is configured in under an hour. Effort scales with the number of endpoints, restart coordination windows, and duplicate-suppression checks across web server and application sensors.

## Participating Stakeholders

**Platform/Observability Team**: Enables sensors, builds rules
**App Owners**: Confirm endpoints and restart windows

## Prerequisites

-   Full Stack monitoring with a supported OneAgent version.
-   Target technology on the supported technologies list.
-   Authority to restart affected processes in a maintenance window.
-   Sample request/response payloads describing fields to capture.

## End state

Capture rules extract business fields from production traffic into `bizevents`. Events carry correct `event.type` and `event.provider`, no duplicates, and validated extracted fields ready for metrics, flows, and dashboards.

## Acceptance / KPIs

**Event coverage**: Target endpoints emit business events at expected volume
**Data quality**: Extracted fields populated with correct types and no duplicates

## Risk consideration

**Duplicated events / payload format**: Multiple enabled sensors or unsupported payloads cause duplicates or empty fields. *Mitigation*: enable one sensor per request, validate in pre-prod, confirm payload content type.

## Official Doc Links

[https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-oneagent](https://docs.dynatrace.com/docs/observe/business-observability/bo-events-capturing/bo-events-capturing-oneagent)

## Best Practices Links

\[Links to the CoE best practices content\]
