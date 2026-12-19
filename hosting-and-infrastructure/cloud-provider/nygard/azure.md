# Use Microsoft Azure as our cloud provider

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which cloud provider should we use?

Most new systems are hosted on a public cloud platform, and the choice of provider shapes the managed services, skills and contracts available. A shared default stops each team choosing separately and fragmenting operations, security and cost management.

**Options considered:**

- Amazon Web Services
- Microsoft Azure (chosen)
- Google Cloud
- Oracle Cloud
- More than one provider

## Decision

We will use Microsoft Azure as our cloud provider.

_Add the reasons this answer fits your organization._

## Consequences

- We integrate closely with Microsoft 365, Entra ID and existing Microsoft licensing.
- Skills, tooling and cost management are built around Azure.
- Moving workloads to another provider later will take real effort.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-provider).
