# Orchestrate data pipelines with Apache Airflow

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we move and transform data for analytics?

Analytics depends on reliable, repeatable movement of data from source systems. A shared approach keeps pipelines testable, monitored and understood by more than one person.

**Options considered:**

- dbt with a separate loader
- Our cloud provider's data integration service
- Apache Airflow (chosen)
- Our analytics platform's built-in pipelines
- Managed connector service

## Decision

We will orchestrate data pipelines with Apache Airflow.

_Add the reasons this answer fits your organization._

## Consequences

- We get flexible, code-defined orchestration across any tool.
- Running Airflow takes engineering effort, even when managed.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-integration).
