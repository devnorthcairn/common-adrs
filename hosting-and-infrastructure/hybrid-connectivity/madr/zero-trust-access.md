---
status: accepted
date: YYYY-MM-DD
---

# Reach cloud services through zero-trust access instead of a network link

## Context and Problem Statement

How should we connect on-premises networks to the cloud?

Hybrid systems depend on reliable, secure links between on-premises and cloud networks. The connection type sets bandwidth, latency, cost and how the networks are secured.

## Considered Options

* Site-to-site VPN
* Dedicated private connection
* SD-WAN
* Zero-trust access without a network link

## Decision Outcome

Chosen option: "Zero-trust access without a network link", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because users and services connect per application, not to whole networks
* Bad, because legacy systems that expect a flat network need rework

## Pros and Cons of the Options

### Site-to-site VPN

* Good, because connections are quick and cheap to set up over the internet
* Bad, because bandwidth and latency depend on the internet and are not guaranteed

### Dedicated private connection

* Good, because we get predictable bandwidth and latency off the public internet
* Bad, because circuits cost more and take weeks to provision

### SD-WAN

* Good, because sites and clouds are managed as one network with central policy
* Bad, because it adds another vendor and platform to operate

### Zero-trust access without a network link

* Good, because users and services connect per application, not to whole networks
* Bad, because legacy systems that expect a flat network need rework

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/hybrid-connectivity).
