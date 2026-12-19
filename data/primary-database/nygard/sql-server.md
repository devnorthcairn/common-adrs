# Use SQL Server or Azure SQL for transactional data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which database should we use for transactional data?

The main database stores the records a system depends on, so it shapes data modelling, consistency, backups and the skills a team needs. A shared default lets teams reuse patterns, tooling and operational knowledge.

**Options considered:**

- PostgreSQL
- SQL Server or Azure SQL (chosen)
- MySQL or MariaDB
- Oracle Database
- A document database
- A managed key-value database

## Decision

We will use SQL Server or Azure SQL for transactional data.

_Add the reasons this answer fits your organization._

## Consequences

- We get strong tooling and close integration with .NET and Microsoft platforms.
- Licensing costs apply outside managed Azure tiers.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/primary-database).
