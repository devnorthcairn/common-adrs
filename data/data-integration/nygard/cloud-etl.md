# Move and transform data with our cloud provider's integration service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we move and transform data for analytics?

Analytics depends on reliable, repeatable movement of data from source systems. A shared approach keeps pipelines testable, monitored and understood by more than one person.

**Options considered:**

- dbt with a separate loader
- Our cloud provider's data integration service (chosen)
- Apache Airflow
- Our analytics platform's built-in pipelines
- Managed connector service

## Decision

We will move and transform data with our cloud provider's integration service.

_Add the reasons this answer fits your organization._

## Consequences

- Pipelines are managed and integrate with our cloud's data stores.
- Visual pipelines can be hard to review and test like code.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-integration).
