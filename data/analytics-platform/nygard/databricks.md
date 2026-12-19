# Use Databricks as our analytics platform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should we use for analytics and reporting data?

Analytical workloads need different storage and compute from day-to-day transactions. Choosing one platform avoids duplicated pipelines, conflicting figures and scattered governance.

**Options considered:**

- Snowflake
- Databricks (chosen)
- Google BigQuery
- Microsoft Fabric
- Amazon Redshift
- Reporting on a relational database

## Decision

We will use Databricks as our analytics platform.

_Add the reasons this answer fits your organization._

## Consequences

- We combine data engineering, analytics and machine learning on open formats.
- The platform suits engineering-heavy teams more than SQL-only analysts.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
