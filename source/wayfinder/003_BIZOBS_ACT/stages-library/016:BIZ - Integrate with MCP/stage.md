---
name: "016:BIZ - Integrate with MCP"
confluencePageId: ""
lastSynced: ""
---

# 016:BIZ - Integrate with MCP

## Description

This stage connects the Dynatrace MCP server to AI assistants so teams can query business events and KPIs in natural language. Configured in the IDE or agent, MCP exposes DQL execution and Davis CoPilot, enabling conversational business observability.

## Tags

ACTION

## Stage Outcome

Business data is accessible to AI agents and developers in natural language. Organizations democratize analysis, accelerate investigations, and embed business observability into AI-driven workflows.

## Stage Outcome Level

Advanced

## Tasks

1. **Install MCP server** — add Dynatrace MCP to the IDE/agent config.
2. **Authenticate** — platform token with required scopes.
3. **Verify** — run a natural-language bizevents query through MCP.
4. **Curate prompts** — share queries and skills for business KPIs.
5. **Govern** — scope tokens and audit usage.

## Effort & Timeline

**Effort:** 0.5–1 day | **Timeline:** 2–4 days

**Rationale:** Single-user setup is quick; team rollout and governance add time.

## Participating Stakeholders

**Observability/Platform Team**: Setup and governance
**Developers**: Consume via AI tools

## Prerequisites

-   Platform token with DQL/CoPilot scopes.
-   MCP-capable client.
-   Validated business events.

## End state

MCP enables natural-language access to business events and KPIs with scoped, audited tokens.

## Acceptance / KPIs

**Access**: NL queries return business data
**Governance**: Tokens scoped and audited

## Risk consideration

**Token/data exposure**: Broad scopes leak data. *Mitigation*: least privilege, rotation, audit.

## Official Doc Links

[https://docs.dynatrace.com/docs/analyze-explore-automate/davis-copilot](https://docs.dynatrace.com/docs/analyze-explore-automate/davis-copilot)

## Best Practices Links

\[Links to the CoE best practices content\]
