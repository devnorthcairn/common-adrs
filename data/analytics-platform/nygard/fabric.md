# Use Microsoft Fabric as our analytics platform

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
- Microsoft Fabric (chosen)
- Amazon Redshift
- Reporting on a relational database

## Decision

We will use Microsoft Fabric as our analytics platform.

_Add the reasons this answer fits your organization._

## Consequences

- We get one platform for data engineering, warehousing and Power BI.
- Capacity-based pricing and a fast-changing feature set need watching.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
