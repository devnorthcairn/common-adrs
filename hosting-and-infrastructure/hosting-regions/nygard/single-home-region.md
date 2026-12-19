# Run workloads and store data in one home-country region

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which regions should we run workloads and store data in?

Region choice decides latency, resilience and where data legally sits. Many customers and regulators ask where data is stored, so a clear answer helps sales and compliance.

**Options considered:**

- One region in our home country (chosen)
- Two regions in our home country or bloc
- Regions near our users
- Global, wherever services are available

## Decision

We will run workloads and store data in one home-country region.

_Add the reasons this answer fits your organization._

## Consequences

- Data residency is simple to explain and evidence.
- A regional outage takes services down unless we plan recovery elsewhere.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hosting-regions).
