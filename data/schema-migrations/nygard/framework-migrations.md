# Change database schemas with our framework's migrations

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we change database schemas?

Uncontrolled schema changes cause outages and environments that don't match. A shared, versioned approach makes database changes reviewable and repeatable.

**Options considered:**

- Our framework's migrations (chosen)
- Flyway or Liquibase
- State-based schema projects
- Numbered SQL scripts applied by hand

## Decision

We will change database schemas with our framework's migrations.

_Add the reasons this answer fits your organization._

## Consequences

- Migrations live with the application code and run in pipelines.
- Each framework has its own tool, so practices differ between teams.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/schema-migrations).
