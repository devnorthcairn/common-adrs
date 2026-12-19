# Use Datadog for logs, metrics and alerts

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
- Datadog (chosen)
- Grafana, Prometheus and Loki
- Elastic

## Decision

We will use Datadog for logs, metrics and alerts.

_Add the reasons this answer fits your organization._

## Consequences

- We get one view across clouds, services and infrastructure.
- Costs grow with hosts, logs and features, so usage needs governance.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/logging-and-monitoring).
