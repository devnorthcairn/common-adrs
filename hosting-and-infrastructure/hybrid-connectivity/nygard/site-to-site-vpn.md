# Connect on-premises networks to the cloud with site-to-site VPN

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we connect on-premises networks to the cloud?

Hybrid systems depend on reliable, secure links between on-premises and cloud networks. The connection type sets bandwidth, latency, cost and how the networks are secured.

**Options considered:**

- Site-to-site VPN (chosen)
- Dedicated private connection
- SD-WAN
- Zero-trust access without a network link

## Decision

We will connect on-premises networks to the cloud with site-to-site VPN.

_Add the reasons this answer fits your organization._

## Consequences

- Connections are quick and cheap to set up over the internet.
- Bandwidth and latency depend on the internet and are not guaranteed.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hybrid-connectivity).
