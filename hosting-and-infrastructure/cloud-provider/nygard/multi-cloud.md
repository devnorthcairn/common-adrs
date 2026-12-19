# Use more than one cloud provider

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which cloud provider should we use?

Most new systems are hosted on a public cloud platform, and the choice of provider shapes the managed services, skills and contracts available. A shared default stops each team choosing separately and fragmenting operations, security and cost management.

**Options considered:**

- Amazon Web Services
- Microsoft Azure
- Google Cloud
- Oracle Cloud
- More than one provider (chosen)

## Decision

We will use more than one cloud provider.

_Add the reasons this answer fits your organization._

## Consequences

- We can pick the best service per workload and reduce reliance on one vendor.
- We run several sets of tooling, skills, security policies and bills.
- Cross-provider networking and data transfer add cost and complexity.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-provider).
