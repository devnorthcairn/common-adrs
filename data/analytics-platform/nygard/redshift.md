# Use Amazon Redshift as our analytics platform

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
- Amazon Redshift (chosen)
- Reporting on a relational database

## Decision

We will use Amazon Redshift as our analytics platform.

_Add the reasons this answer fits your organization._

## Consequences

- We get a warehouse that integrates closely with other AWS data services.
- Cluster sizing or serverless limits need tuning as usage grows.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
