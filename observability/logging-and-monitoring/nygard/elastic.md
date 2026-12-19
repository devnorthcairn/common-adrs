# Use Elastic for logs, metrics and alerts

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tools should we use for logs, metrics and alerts?

Teams need logs, metrics and alerts to spot and diagnose problems before users report them. Shared tooling means incidents can be followed across systems and on-call staff use one set of dashboards.

**Options considered:**

- Azure Monitor and Application Insights
- Amazon CloudWatch
- Google Cloud Observability
- Datadog
- Grafana, Prometheus and Loki
- Elastic (chosen)

## Decision

We will use Elastic for logs, metrics and alerts.

_Add the reasons this answer fits your organization._

## Consequences

- We get powerful search across large volumes of logs.
- Clusters need careful sizing and management, even when hosted.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/logging-and-monitoring).
