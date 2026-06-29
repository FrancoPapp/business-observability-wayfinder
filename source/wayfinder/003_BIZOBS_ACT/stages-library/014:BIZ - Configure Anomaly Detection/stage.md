---
name: "014:BIZ - Configure Anomaly Detection"
confluencePageId: ""
lastSynced: ""
---

# 014:BIZ - Configure Anomaly Detection

## Description

This stage sets up Davis anomaly detection on business events, metrics, or flow KPIs. Teams choose static threshold, auto-adaptive, or seasonal baseline analyzers to fire problems when revenue, conversions, or process health deviate from expected behavior.

## Tags

ACTION

## Stage Outcome

Business deviations trigger Davis problems automatically. Organizations get early warning on revenue drops or conversion collapse instead of discovering them in reports days later.

## Stage Outcome Level

Enhanced

## Tasks

1. **Pick the signal** — bizevent KPI, custom metric, or Business Flow KPI.
2. **Build the timeseries** — ensure the DQL returns a timeseries.
3. **Choose analyzer** — static, auto-adaptive, or seasonal baseline.
4. **Set direction/threshold** — above/below; fixed or AI-suggested.
5. **Name & test** — alert title and event name; verify it fires.

## Effort & Timeline

**Effort:** 0.5–1 day | **Timeline:** 3–5 days

**Rationale:** One detector is quick; tuning thresholds and seasonality adds iteration.

## Participating Stakeholders

**Observability/SRE**: Configure detection
**Business Owners**: Define thresholds

## Prerequisites

-   Validated KPIs/metrics returning a timeseries.
-   Editing access.

## End state

Anomaly detection on business KPIs generates problems with correct titles and tuned sensitivity.

## Acceptance / KPIs

**Detection**: Deviations create problems
**Noise**: False positives minimized

## Risk consideration

**Alert noise**: Tight thresholds spam. *Mitigation*: auto-adaptive/seasonal, validate against history.

## Official Doc Links

[https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection/anomaly-detection-configuration](https://docs.dynatrace.com/docs/dynatrace-intelligence/anomaly-detection/anomaly-detection-configuration)

## Best Practices Links

\[Links to the CoE best practices content\]
