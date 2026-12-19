# Use Google BigQuery as our analytics platform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should we use for analytics and reporting data?

Analytical workloads need different storage and compute from day-to-day transactions. Choosing one platform avoids duplicated pipelines, conflicting figures and scattered governance.

**Options considered:**

- Snowflake
- Databricks
- Google BigQuery (chosen)
- Microsoft Fabric
- Amazon Redshift
- Reporting on a relational database

## Decision

We will use Google BigQuery as our analytics platform.

_Add the reasons this answer fits your organization._

## Consequences

- We get a serverless warehouse with no infrastructure to size.
- It ties analytics to Google Cloud, and query costs need governance.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
