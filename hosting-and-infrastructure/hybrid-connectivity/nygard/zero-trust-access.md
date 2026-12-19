# Reach cloud services through zero-trust access instead of a network link

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we connect on-premises networks to the cloud?

Hybrid systems depend on reliable, secure links between on-premises and cloud networks. The connection type sets bandwidth, latency, cost and how the networks are secured.

**Options considered:**

- Site-to-site VPN
- Dedicated private connection
- SD-WAN
- Zero-trust access without a network link (chosen)

## Decision

We will reach cloud services through zero-trust access instead of a network link.

_Add the reasons this answer fits your organization._

## Consequences

- Users and services connect per application, not to whole networks.
- Legacy systems that expect a flat network need rework.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hybrid-connectivity).
