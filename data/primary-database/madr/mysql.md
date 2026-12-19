---
status: accepted
date: YYYY-MM-DD
---

# Use MySQL or MariaDB for transactional data

## Context and Problem Statement

Which database should we use for transactional data?

The main database stores the records a system depends on, so it shapes data modelling, consistency, backups and the skills a team needs. A shared default lets teams reuse patterns, tooling and operational knowledge.

## Considered Options

* PostgreSQL
* SQL Server or Azure SQL
* MySQL or MariaDB
* Oracle Database
* A document database
* A managed key-value database

## Decision Outcome

Chosen option: "MySQL or MariaDB", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get a widely known, well-supported relational database with broad hosting options
* Bad, because some advanced SQL features and extensions are weaker than in PostgreSQL

## Pros and Cons of the Options

### PostgreSQL

* Good, because we get a mature, open-source relational database offered as a managed service by every major cloud
* Bad, because advanced tuning and high availability need PostgreSQL-specific skills

### SQL Server or Azure SQL

* Good, because we get strong tooling and close integration with .NET and Microsoft platforms
* Bad, because licensing costs apply outside managed Azure tiers

### MySQL or MariaDB

* Good, because we get a widely known, well-supported relational database with broad hosting options
* Bad, because some advanced SQL features and extensions are weaker than in PostgreSQL

### Oracle Database

* Good, because we get enterprise features and continuity with existing Oracle systems
* Bad, because licensing and support costs are high, and skills are specialized

### A document database

* Good, because we store flexible, nested records without a fixed schema
* Bad, because joins, reporting and cross-record consistency need more design effort

### A managed key-value database

* Good, because we get very high scale with little operational effort
* Bad, because access patterns must be designed up front, and ad hoc queries are limited

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/primary-database).
