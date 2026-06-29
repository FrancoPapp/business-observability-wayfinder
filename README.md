# Business Observability Wayfinder

An AI-readable wayfinder for delivering **Business Observability** with Dynatrace. Content follows the [wayfinder-engine](https://github.com/dynatrace-ace/wayfinder-engine) stage format: each stage is a self-contained markdown file under `source/wayfinder/`, designed to be parsed by AI agents and rendered into pathways, project plans, and workshops.

## Sections

### 1. Platform Setup (`001_PLATFORM_SETUP`)
Capture business events from every available source.

| # | Stage | What it does |
|---|-------|-------------|
| 001 | Capture BizEvents with OneAgent | Capture rules from HTTP traffic, no code change |
| 002 | Data Extraction from Logs | OpenPipeline extraction from log streams |
| 003 | Data Extraction from RUM | RUM JS/SDK + user event/session extraction |
| 004 | Data Extraction from Spans | OneAgent spans + OpenTelemetry traces |
| 005 | Data Extraction via Extension or Workflow | Automation and external-source polling |
| 006 | Ingest Data via API | Business Events REST endpoint |

### 2. Business Observability — Observe & Analyze (`002_BIZOBS_OBSERVE_ANALYZE`)
| # | Stage |
|---|-------|
| 007 | Explore Business Events |
| 008 | Create Custom Metrics |
| 009 | Monitor Processes with Business Flow |
| 010 | Adjust Monitoring Configuration |
| 011 | Expand Instrumentation |
| 012 | Leverage Dashboards |
| 013 | Detect Bottlenecks & Inefficiencies |

### 3. Business Observability — Act (`003_BIZOBS_ACT`)
| # | Stage |
|---|-------|
| 014 | Configure Anomaly Detection |
| 015 | Build Automations |
| 016 | Integrate with MCP |

## Stage format

Each `source/wayfinder/<GROUP>/stages-library/<NNN:CODE - Title>/stage.md` contains: frontmatter (`name`), Description, Tags, Stage Outcome, Stage Outcome Level, Tasks, Effort & Timeline, Participating Stakeholders, Prerequisites, End state, Acceptance/KPIs, Risk consideration, Official Doc Links, Best Practices Links.

See [AGENTS.md](AGENTS.md) for AI-agent conventions.
