# Access the database with hand-written SQL and a lightweight mapper

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should application code read and write the database?

How code talks to the database affects performance, security and how easily schemas can change. A shared approach makes code familiar across teams.

**Options considered:**

- A full ORM
- A lightweight mapper with hand-written SQL (chosen)
- Stored procedures
- A type-safe query builder

## Decision

We will access the database with hand-written SQL and a lightweight mapper.

_Add the reasons this answer fits your organization._

## Consequences

- Queries are explicit and fast.
- More code to write and keep in step with the schema.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-access).
