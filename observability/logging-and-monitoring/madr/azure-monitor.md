---
status: accepted
date: YYYY-MM-DD
---

# Use Azure Monitor and Application Insights for logs, metrics and alerts

## Context and Problem Statement

Which tools should we use for logs, metrics and alerts?

Teams need logs, metrics and alerts to spot and diagnose problems before users report them. Shared tooling means incidents can be followed across systems and on-call staff use one set of dashboards.

## Considered Options

* Azure Monitor and Application Insights
* Amazon CloudWatch
* Google Cloud Observability
* Datadog
* Grafana, Prometheus and Loki
* Elastic

## Decision Outcome

Chosen option: "Azure Monitor and Application Insights", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because telemetry from Azure services is collected with little set-up
* Bad, because ingestion costs grow quickly without sampling and retention limits

## Pros and Cons of the Options

### Azure Monitor and Application Insights

* Good, because telemetry from Azure services is collected with little set-up
* Bad, because ingestion costs grow quickly without sampling and retention limits

### Amazon CloudWatch

* Good, because telemetry from AWS services is collected with little set-up
* Bad, because cross-service investigation is harder than in dedicated observability tools

### Google Cloud Observability

* Good, because telemetry from Google Cloud services is collected with little set-up
* Bad, because workloads on other platforms need agents and extra configuration

### Datadog

* Good, because we get one view across clouds, services and infrastructure
* Bad, because costs grow with hosts, logs and features, so usage needs governance

### Grafana, Prometheus and Loki

* Good, because we get open-source tooling we can run ourselves or buy as a managed service
* Bad, because self-hosting means owning storage, scaling and upgrades

### Elastic

* Good, because we get powerful search across large volumes of logs
* Bad, because clusters need careful sizing and management, even when hosted

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/logging-and-monitoring).
