# Manage database schemas as a desired state

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we change database schemas?

Uncontrolled schema changes cause outages and environments that don't match. A shared, versioned approach makes database changes reviewable and repeatable.

**Options considered:**

- Our framework's migrations
- Flyway or Liquibase
- State-based schema projects (chosen)
- Numbered SQL scripts applied by hand

## Decision

We will manage database schemas as a desired state.

_Add the reasons this answer fits your organization._

## Consequences

- Tools work out the changes from the target schema.
- Generated changes need careful review to avoid data loss.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/schema-migrations).
