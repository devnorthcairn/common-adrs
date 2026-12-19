# Model analytics data with Data Vault

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we model data for analytics?

The modeling approach decides how understandable, consistent and maintainable analytics data is. A shared approach helps analysts and engineers work on the same models.

**Options considered:**

- Dimensional (star schemas)
- Medallion layers (bronze, silver, gold)
- Data Vault (chosen)
- Wide denormalized tables

## Decision

We will model analytics data with Data Vault.

_Add the reasons this answer fits your organization._

## Consequences

- History is kept in full, and new sources are added easily.
- Models are complex and still need marts on top for reporting.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-modelling-approach).
