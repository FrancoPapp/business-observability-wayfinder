# AI Agent Instructions

This repository is a **Business Observability wayfinder** in the [wayfinder-engine](https://github.com/dynatrace-ace/wayfinder-engine) stage format. It is built to be read and processed by AI agents.

## Structure
- `source/wayfinder/<NNN_GROUP>/stages-library/<NNN:CODE - Title>/stage.md` — one stage per folder.
- Three groups: `001_PLATFORM_SETUP`, `002_BIZOBS_OBSERVE_ANALYZE`, `003_BIZOBS_ACT`.
- Stages are numbered 001–016 across the journey.

## stage.md schema
Frontmatter: `name`, `confluencePageId`, `lastSynced`. Body sections in order: Description, Tags, Stage Outcome, Stage Outcome Level, Tasks, Effort & Timeline, Participating Stakeholders, Prerequisites, End state, Acceptance / KPIs, Risk consideration, Official Doc Links, Best Practices Links.

## Conventions
- Tags: `SETUP` or `ACTION`. Outcome levels: Foundational, Enhanced, Advanced.
- Keep tasks as numbered, imperative, verifiable steps.
- Before writing DQL, validate syntax against Dynatrace DQL docs.
- Doc links point to docs.dynatrace.com Business Observability paths.

## Don't
- Don't rename folders away from the `NNN:CODE - Title` convention.
- Don't add app code; this repo is markdown stage content only.
