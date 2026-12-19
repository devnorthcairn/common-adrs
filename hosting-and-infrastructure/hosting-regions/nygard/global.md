# Run workloads in any region where services are available

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which regions should we run workloads and store data in?

Region choice decides latency, resilience and where data legally sits. Many customers and regulators ask where data is stored, so a clear answer helps sales and compliance.

**Options considered:**

- One region in our home country
- Two regions in our home country or bloc
- Regions near our users
- Global, wherever services are available (chosen)

## Decision

We will run workloads in any region where services are available.

_Add the reasons this answer fits your organization._

## Consequences

- We get the widest choice of services and capacity.
- We must check data protection rules for every region used.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hosting-regions).
