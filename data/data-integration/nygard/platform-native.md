# Use our analytics platform's built-in pipelines

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we move and transform data for analytics?

Analytics depends on reliable, repeatable movement of data from source systems. A shared approach keeps pipelines testable, monitored and understood by more than one person.

**Options considered:**

- dbt with a separate loader
- Our cloud provider's data integration service
- Apache Airflow
- Our analytics platform's built-in pipelines (chosen)
- Managed connector service

## Decision

We will use our analytics platform's built-in pipelines.

_Add the reasons this answer fits your organization._

## Consequences

- Pipelines live next to the data with one set of permissions.
- They tie pipelines to that platform.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-integration).
