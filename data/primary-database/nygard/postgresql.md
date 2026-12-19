# Use PostgreSQL for transactional data

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which database should we use for transactional data?

The main database stores the records a system depends on, so it shapes data modelling, consistency, backups and the skills a team needs. A shared default lets teams reuse patterns, tooling and operational knowledge.

**Options considered:**

- PostgreSQL (chosen)
- SQL Server or Azure SQL
- MySQL or MariaDB
- Oracle Database
- A document database
- A managed key-value database

## Decision

We will use PostgreSQL for transactional data.

_Add the reasons this answer fits your organization._

## Consequences

- We get a mature, open-source relational database offered as a managed service by every major cloud.
- Advanced tuning and high availability need PostgreSQL-specific skills.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/primary-database).
