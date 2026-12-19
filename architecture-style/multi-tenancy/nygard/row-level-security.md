# Separate tenants with row-level security in a shared database

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we separate customers' data in shared applications?

Shared applications must keep each customer's data separate. The isolation model affects security, cost, operations and what customers can be promised.

**Options considered:**

- Shared database with a tenant column
- Shared database with row-level security (chosen)
- A database per tenant
- A full deployment per tenant

## Decision

We will separate tenants with row-level security in a shared database.

_Add the reasons this answer fits your organization._

## Consequences

- The database enforces tenant isolation even if code forgets.
- Policies add complexity and must be tested carefully.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-tenancy).
