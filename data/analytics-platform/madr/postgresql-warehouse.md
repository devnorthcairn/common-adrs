---
status: accepted
date: YYYY-MM-DD
---

# Report from a relational database instead of a dedicated analytics platform

## Context and Problem Statement

Which platform should we use for analytics and reporting data?

Analytical workloads need different storage and compute from day-to-day transactions. Choosing one platform avoids duplicated pipelines, conflicting figures and scattered governance.

## Considered Options

* Snowflake
* Databricks
* Google BigQuery
* Microsoft Fabric
* Amazon Redshift
* Reporting on a relational database

## Decision Outcome

Chosen option: "Reporting on a relational database", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we avoid a new platform while data volumes are modest
* Bad, because large or complex analytical workloads will outgrow it and need a move later

## Pros and Cons of the Options

### Snowflake

* Good, because we get a SQL-centric warehouse that separates storage from compute and runs on any major cloud
* Bad, because usage-based pricing needs active monitoring to avoid surprises

### Databricks

* Good, because we combine data engineering, analytics and machine learning on open formats
* Bad, because the platform suits engineering-heavy teams more than SQL-only analysts

### Google BigQuery

* Good, because we get a serverless warehouse with no infrastructure to size
* Bad, because it ties analytics to Google Cloud, and query costs need governance

### Microsoft Fabric

* Good, because we get one platform for data engineering, warehousing and Power BI
* Bad, because capacity-based pricing and a fast-changing feature set need watching

### Amazon Redshift

* Good, because we get a warehouse that integrates closely with other AWS data services
* Bad, because cluster sizing or serverless limits need tuning as usage grows

### Reporting on a relational database

* Good, because we avoid a new platform while data volumes are modest
* Bad, because large or complex analytical workloads will outgrow it and need a move later

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform).
