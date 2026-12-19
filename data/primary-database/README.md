# Which database should we use for transactional data?

The main database stores the records a system depends on, so it shapes data modelling, consistency, backups and the skills a team needs. A shared default lets teams reuse patterns, tooling and operational knowledge.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| PostgreSQL | We get a mature, open-source relational database offered as a managed service by every major cloud. | Advanced tuning and high availability need PostgreSQL-specific skills. | [Nygard](nygard/postgresql.md) · [MADR](madr/postgresql.md) |
| SQL Server or Azure SQL | We get strong tooling and close integration with .NET and Microsoft platforms. | Licensing costs apply outside managed Azure tiers. | [Nygard](nygard/sql-server.md) · [MADR](madr/sql-server.md) |
| MySQL or MariaDB | We get a widely known, well-supported relational database with broad hosting options. | Some advanced SQL features and extensions are weaker than in PostgreSQL. | [Nygard](nygard/mysql.md) · [MADR](madr/mysql.md) |
| Oracle Database | We get enterprise features and continuity with existing Oracle systems. | Licensing and support costs are high, and skills are specialized. | [Nygard](nygard/oracle.md) · [MADR](madr/oracle.md) |
| A document database | We store flexible, nested records without a fixed schema. | Joins, reporting and cross-record consistency need more design effort. | [Nygard](nygard/document-database.md) · [MADR](madr/document-database.md) |
| A managed key-value database | We get very high scale with little operational effort. | Access patterns must be designed up front, and ad hoc queries are limited. | [Nygard](nygard/key-value-database.md) · [MADR](madr/key-value-database.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/primary-database), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
