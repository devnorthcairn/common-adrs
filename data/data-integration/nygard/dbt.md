# Transform analytics data with dbt

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we move and transform data for analytics?

Analytics depends on reliable, repeatable movement of data from source systems. A shared approach keeps pipelines testable, monitored and understood by more than one person.

**Options considered:**

- dbt with a separate loader (chosen)
- Our cloud provider's data integration service
- Apache Airflow
- Our analytics platform's built-in pipelines
- Managed connector service

## Decision

We will transform analytics data with dbt.

_Add the reasons this answer fits your organization._

## Consequences

- Transformations are version-controlled, tested SQL.
- We still need a separate tool to extract and load data.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-integration).
