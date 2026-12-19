---
status: accepted
date: YYYY-MM-DD
---

# Separate tenants with row-level security in a shared database

## Context and Problem Statement

How should we separate customers' data in shared applications?

Shared applications must keep each customer's data separate. The isolation model affects security, cost, operations and what customers can be promised.

## Considered Options

* Shared database with a tenant column
* Shared database with row-level security
* A database per tenant
* A full deployment per tenant

## Decision Outcome

Chosen option: "Shared database with row-level security", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because the database enforces tenant isolation even if code forgets
* Bad, because policies add complexity and must be tested carefully

## Pros and Cons of the Options

### Shared database with a tenant column

* Good, because it is the cheapest and simplest to operate at scale
* Bad, because every query must filter by tenant, so mistakes can expose data

### Shared database with row-level security

* Good, because the database enforces tenant isolation even if code forgets
* Bad, because policies add complexity and must be tested carefully

### A database per tenant

* Good, because isolation, backups and data residency per tenant are straightforward
* Bad, because schema changes and operations multiply with every tenant

### A full deployment per tenant

* Good, because tenants are completely isolated and can be customized
* Bad, because cost and operational effort grow with every customer

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-tenancy).
