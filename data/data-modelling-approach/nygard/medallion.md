# Organize analytics data in medallion layers

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we model data for analytics?

The modeling approach decides how understandable, consistent and maintainable analytics data is. A shared approach helps analysts and engineers work on the same models.

**Options considered:**

- Dimensional (star schemas)
- Medallion layers (bronze, silver, gold) (chosen)
- Data Vault
- Wide denormalized tables

## Decision

We will organize analytics data in medallion layers.

_Add the reasons this answer fits your organization._

## Consequences

- Raw, cleaned and business-ready data are clearly separated.
- Layers can multiply storage and pipeline effort.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-modelling-approach).
