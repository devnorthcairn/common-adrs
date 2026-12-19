# Use a managed key-value database for transactional data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which database should we use for transactional data?

The main database stores the records a system depends on, so it shapes data modelling, consistency, backups and the skills a team needs. A shared default lets teams reuse patterns, tooling and operational knowledge.

**Options considered:**

- PostgreSQL
- SQL Server or Azure SQL
- MySQL or MariaDB
- Oracle Database
- A document database
- A managed key-value database (chosen)

## Decision

We will use a managed key-value database for transactional data.

_Add the reasons this answer fits your organization._

## Consequences

- We get very high scale with little operational effort.
- Access patterns must be designed up front, and ad hoc queries are limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/primary-database).
