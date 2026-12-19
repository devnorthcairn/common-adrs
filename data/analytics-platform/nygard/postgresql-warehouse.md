# Report from a relational database instead of a dedicated analytics platform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should we use for analytics and reporting data?

Analytical workloads need different storage and compute from day-to-day transactions. Choosing one platform avoids duplicated pipelines, conflicting figures and scattered governance.

**Options considered:**

- Snowflake
- Databricks
- Google BigQuery
- Microsoft Fabric
- Amazon Redshift
- Reporting on a relational database (chosen)

## Decision

We will report from a relational database instead of a dedicated analytics platform.

_Add the reasons this answer fits your organization._

## Consequences

- We avoid a new platform while data volumes are modest.
- Large or complex analytical workloads will outgrow it and need a move later.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
