# Run workloads across two regions within our home country or bloc

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which regions should we run workloads and store data in?

Region choice decides latency, resilience and where data legally sits. Many customers and regulators ask where data is stored, so a clear answer helps sales and compliance.

**Options considered:**

- One region in our home country
- Two regions in our home country or bloc (chosen)
- Regions near our users
- Global, wherever services are available

## Decision

We will run workloads across two regions within our home country or bloc.

_Add the reasons this answer fits your organization._

## Consequences

- We can recover from a regional outage while keeping data residency.
- Running and replicating across two regions costs more.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hosting-regions).
