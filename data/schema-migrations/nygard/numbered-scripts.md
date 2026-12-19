# Change database schemas with numbered SQL scripts applied by a person

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we change database schemas?

Uncontrolled schema changes cause outages and environments that don't match. A shared, versioned approach makes database changes reviewable and repeatable.

**Options considered:**

- Our framework's migrations
- Flyway or Liquibase
- State-based schema projects
- Numbered SQL scripts applied by hand (chosen)

## Decision

We will change database schemas with numbered SQL scripts applied by a person.

_Add the reasons this answer fits your organization._

## Consequences

- Every change is reviewed and applied deliberately.
- It relies on people applying scripts in order, so environments can drift.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/schema-migrations).
