# Load data with a managed connector service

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
- Our analytics platform's built-in pipelines
- Managed connector service (chosen)

## Decision

We will load data with a managed connector service.

_Add the reasons this answer fits your organization._

## Consequences

- Common sources sync with almost no engineering.
- Usage-based pricing grows with data volume.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-integration).
