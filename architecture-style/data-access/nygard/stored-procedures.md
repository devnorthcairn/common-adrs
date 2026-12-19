# Access the database through stored procedures

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should application code read and write the database?

How code talks to the database affects performance, security and how easily schemas can change. A shared approach makes code familiar across teams.

**Options considered:**

- A full ORM
- A lightweight mapper with hand-written SQL
- Stored procedures (chosen)
- A type-safe query builder

## Decision

We will access the database through stored procedures.

_Add the reasons this answer fits your organization._

## Consequences

- Data rules and permissions are enforced in the database.
- Logic is split between application and database code.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-access).
