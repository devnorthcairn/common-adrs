# How should we change database schemas?

Uncontrolled schema changes cause outages and environments that don't match. A shared, versioned approach makes database changes reviewable and repeatable.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our framework's migrations | Migrations live with the application code and run in pipelines. | Each framework has its own tool, so practices differ between teams. | [Nygard](nygard/framework-migrations.md) · [MADR](madr/framework-migrations.md) |
| Flyway or Liquibase | We get one versioned migration process across languages and databases. | It is another tool for teams to learn. | [Nygard](nygard/flyway-liquibase.md) · [MADR](madr/flyway-liquibase.md) |
| State-based schema projects | Tools work out the changes from the target schema. | Generated changes need careful review to avoid data loss. | [Nygard](nygard/state-based.md) · [MADR](madr/state-based.md) |
| Numbered SQL scripts applied by hand | Every change is reviewed and applied deliberately. | It relies on people applying scripts in order, so environments can drift. | [Nygard](nygard/numbered-scripts.md) · [MADR](madr/numbered-scripts.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/schema-migrations), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
