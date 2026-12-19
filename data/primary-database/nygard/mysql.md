# Use MySQL or MariaDB for transactional data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which database should we use for transactional data?

The main database stores the records a system depends on, so it shapes data modelling, consistency, backups and the skills a team needs. A shared default lets teams reuse patterns, tooling and operational knowledge.

**Options considered:**

- PostgreSQL
- SQL Server or Azure SQL
- MySQL or MariaDB (chosen)
- Oracle Database
- A document database
- A managed key-value database

## Decision

We will use MySQL or MariaDB for transactional data.

_Add the reasons this answer fits your organization._

## Consequences

- We get a widely known, well-supported relational database with broad hosting options.
- Some advanced SQL features and extensions are weaker than in PostgreSQL.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/primary-database).
