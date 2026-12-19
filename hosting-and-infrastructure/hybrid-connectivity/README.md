# How should we connect on-premises networks to the cloud?

Hybrid systems depend on reliable, secure links between on-premises and cloud networks. The connection type sets bandwidth, latency, cost and how the networks are secured.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Site-to-site VPN | Connections are quick and cheap to set up over the internet. | Bandwidth and latency depend on the internet and are not guaranteed. | [Nygard](nygard/site-to-site-vpn.md) · [MADR](madr/site-to-site-vpn.md) |
| Dedicated private connection | We get predictable bandwidth and latency off the public internet. | Circuits cost more and take weeks to provision. | [Nygard](nygard/private-circuit.md) · [MADR](madr/private-circuit.md) |
| SD-WAN | Sites and clouds are managed as one network with central policy. | It adds another vendor and platform to operate. | [Nygard](nygard/sd-wan.md) · [MADR](madr/sd-wan.md) |
| Zero-trust access without a network link | Users and services connect per application, not to whole networks. | Legacy systems that expect a flat network need rework. | [Nygard](nygard/zero-trust-access.md) · [MADR](madr/zero-trust-access.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/hybrid-connectivity), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
