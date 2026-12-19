# Give each tenant its own deployment

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we separate customers' data in shared applications?

Shared applications must keep each customer's data separate. The isolation model affects security, cost, operations and what customers can be promised.

**Options considered:**

- Shared database with a tenant column
- Shared database with row-level security
- A database per tenant
- A full deployment per tenant (chosen)

## Decision

We will give each tenant its own deployment.

_Add the reasons this answer fits your organization._

## Consequences

- Tenants are completely isolated and can be customized.
- Cost and operational effort grow with every customer.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-tenancy).
