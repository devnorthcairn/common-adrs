# Connect on-premises networks to the cloud with a dedicated private connection

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we connect on-premises networks to the cloud?

Hybrid systems depend on reliable, secure links between on-premises and cloud networks. The connection type sets bandwidth, latency, cost and how the networks are secured.

**Options considered:**

- Site-to-site VPN
- Dedicated private connection (chosen)
- SD-WAN
- Zero-trust access without a network link

## Decision

We will connect on-premises networks to the cloud with a dedicated private connection.

_Add the reasons this answer fits your organization._

## Consequences

- We get predictable bandwidth and latency off the public internet.
- Circuits cost more and take weeks to provision.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hybrid-connectivity).
