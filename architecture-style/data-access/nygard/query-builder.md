# Access the database with a type-safe query builder

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should application code read and write the database?

How code talks to the database affects performance, security and how easily schemas can change. A shared approach makes code familiar across teams.

**Options considered:**

- A full ORM
- A lightweight mapper with hand-written SQL
- Stored procedures
- A type-safe query builder (chosen)

## Decision

We will access the database with a type-safe query builder.

_Add the reasons this answer fits your organization._

## Consequences

- Queries are composable and checked at build time.
- Teams learn the builder's own syntax.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-access).
