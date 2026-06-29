---
name: "015:BIZ - Build Automations"
confluencePageId: ""
lastSynced: ""
---

# 015:BIZ - Build Automations

## Description

This stage builds Workflows to act on business events — alerting, reporting, remediation, and integrations. Triggered by problems, schedules, or events, workflows route notifications, generate email reports of DQL results, and call external systems (ServiceNow, Slack, Jira).

## Tags

ACTION

## Stage Outcome

Business insight becomes action. Organizations close the loop from detection to response, automatically notifying owners, opening tickets, or reporting KPIs without manual effort.

## Stage Outcome Level

Advanced

## Tasks

1. **Define trigger** — problem, schedule, or bizevent.
2. **Build the workflow** — DQL/query, transform, and action steps.
3. **Configure outputs** — email report, ServiceNow/Slack/Jira, or remediation.
4. **Add resilience** — retries and error handling.
5. **Validate** — run end-to-end and confirm delivery.

## Effort & Timeline

**Effort:** 1–3 days | **Timeline:** 1–2 weeks

**Rationale:** One workflow is quick; integrations and approvals extend timeline.

## Participating Stakeholders

**Observability Team**: Builds workflows
**Owners/IT**: Define actions and targets

## Prerequisites

-   Anomaly detection or KPIs available.
-   Integration credentials.

## End state

Workflows reliably notify, report, or remediate from business signals with error handling.

## Acceptance / KPIs

**Reliability**: Workflows succeed
**Closure**: Detection→action automated

## Risk consideration

**Automation blast radius**: Bad remediation causes harm. *Mitigation*: dry-run, approvals, scoped actions.

## Official Doc Links

[https://docs.dynatrace.com/docs/analyze-explore-automate/workflows](https://docs.dynatrace.com/docs/analyze-explore-automate/workflows)

## Best Practices Links

\[Links to the CoE best practices content\]
