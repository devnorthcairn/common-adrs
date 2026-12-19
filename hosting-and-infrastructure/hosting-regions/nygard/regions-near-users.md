# Run workloads in regions close to our users

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which regions should we run workloads and store data in?

Region choice decides latency, resilience and where data legally sits. Many customers and regulators ask where data is stored, so a clear answer helps sales and compliance.

**Options considered:**

- One region in our home country
- Two regions in our home country or bloc
- Regions near our users (chosen)
- Global, wherever services are available

## Decision

We will run workloads in regions close to our users.

_Add the reasons this answer fits your organization._

## Consequences

- Users get lower latency wherever they are.
- Data residency and compliance vary by region and need tracking.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hosting-regions).
