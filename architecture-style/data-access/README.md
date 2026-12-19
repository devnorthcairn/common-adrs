# How should application code read and write the database?

How code talks to the database affects performance, security and how easily schemas can change. A shared approach makes code familiar across teams.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A full ORM | Common operations need little code, and models are typed. | Generated queries can be inefficient without care. | [Nygard](nygard/full-orm.md) · [MADR](madr/full-orm.md) |
| A lightweight mapper with hand-written SQL | Queries are explicit and fast. | More code to write and keep in step with the schema. | [Nygard](nygard/micro-orm.md) · [MADR](madr/micro-orm.md) |
| Stored procedures | Data rules and permissions are enforced in the database. | Logic is split between application and database code. | [Nygard](nygard/stored-procedures.md) · [MADR](madr/stored-procedures.md) |
| A type-safe query builder | Queries are composable and checked at build time. | Teams learn the builder's own syntax. | [Nygard](nygard/query-builder.md) · [MADR](madr/query-builder.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/data-access), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
