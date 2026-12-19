# Which platform should we use for analytics and reporting data?

Analytical workloads need different storage and compute from day-to-day transactions. Choosing one platform avoids duplicated pipelines, conflicting figures and scattered governance.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Snowflake | We get a SQL-centric warehouse that separates storage from compute and runs on any major cloud. | Usage-based pricing needs active monitoring to avoid surprises. | [Nygard](nygard/snowflake.md) · [MADR](madr/snowflake.md) |
| Databricks | We combine data engineering, analytics and machine learning on open formats. | The platform suits engineering-heavy teams more than SQL-only analysts. | [Nygard](nygard/databricks.md) · [MADR](madr/databricks.md) |
| Google BigQuery | We get a serverless warehouse with no infrastructure to size. | It ties analytics to Google Cloud, and query costs need governance. | [Nygard](nygard/bigquery.md) · [MADR](madr/bigquery.md) |
| Microsoft Fabric | We get one platform for data engineering, warehousing and Power BI. | Capacity-based pricing and a fast-changing feature set need watching. | [Nygard](nygard/fabric.md) · [MADR](madr/fabric.md) |
| Amazon Redshift | We get a warehouse that integrates closely with other AWS data services. | Cluster sizing or serverless limits need tuning as usage grows. | [Nygard](nygard/redshift.md) · [MADR](madr/redshift.md) |
| Reporting on a relational database | We avoid a new platform while data volumes are modest. | Large or complex analytical workloads will outgrow it and need a move later. | [Nygard](nygard/postgresql-warehouse.md) · [MADR](madr/postgresql-warehouse.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/analytics-platform), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
