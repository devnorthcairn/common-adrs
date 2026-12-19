# Change database schemas with Flyway or Liquibase

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we change database schemas?

Uncontrolled schema changes cause outages and environments that don't match. A shared, versioned approach makes database changes reviewable and repeatable.

**Options considered:**

- Our framework's migrations
- Flyway or Liquibase (chosen)
- State-based schema projects
- Numbered SQL scripts applied by hand

## Decision

We will change database schemas with Flyway or Liquibase.

_Add the reasons this answer fits your organization._

## Consequences

- We get one versioned migration process across languages and databases.
- It is another tool for teams to learn.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/schema-migrations).
