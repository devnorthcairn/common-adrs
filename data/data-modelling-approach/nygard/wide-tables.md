# Model analytics data as wide denormalized tables

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we model data for analytics?

The modeling approach decides how understandable, consistent and maintainable analytics data is. A shared approach helps analysts and engineers work on the same models.

**Options considered:**

- Dimensional (star schemas)
- Medallion layers (bronze, silver, gold)
- Data Vault
- Wide denormalized tables (chosen)

## Decision

We will model analytics data as wide denormalized tables.

_Add the reasons this answer fits your organization._

## Consequences

- Queries are simple, and modern warehouses handle them well.
- The same logic tends to be repeated across tables.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-modelling-approach).
