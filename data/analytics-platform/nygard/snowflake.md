# Use Snowflake as our analytics platform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should we use for analytics and reporting data?

Analytical workloads need different storage and compute from day-to-day transactions. Choosing one platform avoids duplicated pipelines, conflicting figures and scattered governance.

**Options considered:**

- Snowflake (chosen)
- Databricks
- Google BigQuery
- Microsoft Fabric
- Amazon Redshift
- Reporting on a relational database

## Decision

We will use Snowflake as our analytics platform.

_Add the reasons this answer fits your organization._

## Consequences

- We get a SQL-centric warehouse that separates storage from compute and runs on any major cloud.
- Usage-based pricing needs active monitoring to avoid surprises.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
