# How should we move and transform data for analytics?

Analytics depends on reliable, repeatable movement of data from source systems. A shared approach keeps pipelines testable, monitored and understood by more than one person.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| dbt with a separate loader | Transformations are version-controlled, tested SQL. | We still need a separate tool to extract and load data. | [Nygard](nygard/dbt.md) · [MADR](madr/dbt.md) |
| Our cloud provider's data integration service | Pipelines are managed and integrate with our cloud's data stores. | Visual pipelines can be hard to review and test like code. | [Nygard](nygard/cloud-etl.md) · [MADR](madr/cloud-etl.md) |
| Apache Airflow | We get flexible, code-defined orchestration across any tool. | Running Airflow takes engineering effort, even when managed. | [Nygard](nygard/airflow.md) · [MADR](madr/airflow.md) |
| Our analytics platform's built-in pipelines | Pipelines live next to the data with one set of permissions. | They tie pipelines to that platform. | [Nygard](nygard/platform-native.md) · [MADR](madr/platform-native.md) |
| Managed connector service | Common sources sync with almost no engineering. | Usage-based pricing grows with data volume. | [Nygard](nygard/managed-connectors.md) · [MADR](madr/managed-connectors.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/data-integration), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
