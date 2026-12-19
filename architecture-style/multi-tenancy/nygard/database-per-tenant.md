# Give each tenant its own database

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we separate customers' data in shared applications?

Shared applications must keep each customer's data separate. The isolation model affects security, cost, operations and what customers can be promised.

**Options considered:**

- Shared database with a tenant column
- Shared database with row-level security
- A database per tenant (chosen)
- A full deployment per tenant

## Decision

We will give each tenant its own database.

_Add the reasons this answer fits your organization._

## Consequences

- Isolation, backups and data residency per tenant are straightforward.
- Schema changes and operations multiply with every tenant.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-tenancy).
