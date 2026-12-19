# Separate tenants with a tenant id in a shared database

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we separate customers' data in shared applications?

Shared applications must keep each customer's data separate. The isolation model affects security, cost, operations and what customers can be promised.

**Options considered:**

- Shared database with a tenant column (chosen)
- Shared database with row-level security
- A database per tenant
- A full deployment per tenant

## Decision

We will separate tenants with a tenant id in a shared database.

_Add the reasons this answer fits your organization._

## Consequences

- It is the cheapest and simplest to operate at scale.
- Every query must filter by tenant, so mistakes can expose data.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-tenancy).
