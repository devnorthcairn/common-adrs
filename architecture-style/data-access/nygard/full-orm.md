# Access the database through a full ORM

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should application code read and write the database?

How code talks to the database affects performance, security and how easily schemas can change. A shared approach makes code familiar across teams.

**Options considered:**

- A full ORM (chosen)
- A lightweight mapper with hand-written SQL
- Stored procedures
- A type-safe query builder

## Decision

We will access the database through a full ORM.

_Add the reasons this answer fits your organization._

## Consequences

- Common operations need little code, and models are typed.
- Generated queries can be inefficient without care.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-access).
