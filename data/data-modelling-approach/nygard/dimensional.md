# Model analytics data as dimensional star schemas

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we model data for analytics?

The modeling approach decides how understandable, consistent and maintainable analytics data is. A shared approach helps analysts and engineers work on the same models.

**Options considered:**

- Dimensional (star schemas) (chosen)
- Medallion layers (bronze, silver, gold)
- Data Vault
- Wide denormalized tables

## Decision

We will model analytics data as dimensional star schemas.

_Add the reasons this answer fits your organization._

## Consequences

- Reports are fast and easy for analysts to understand.
- Changing source systems need careful mapping into dimensions.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/data-modelling-approach).
