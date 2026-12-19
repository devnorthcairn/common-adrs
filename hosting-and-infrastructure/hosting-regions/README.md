# Which regions should we run workloads and store data in?

Region choice decides latency, resilience and where data legally sits. Many customers and regulators ask where data is stored, so a clear answer helps sales and compliance.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| One region in our home country | Data residency is simple to explain and evidence. | A regional outage takes services down unless we plan recovery elsewhere. | [Nygard](nygard/single-home-region.md) · [MADR](madr/single-home-region.md) |
| Two regions in our home country or bloc | We can recover from a regional outage while keeping data residency. | Running and replicating across two regions costs more. | [Nygard](nygard/paired-home-regions.md) · [MADR](madr/paired-home-regions.md) |
| Regions near our users | Users get lower latency wherever they are. | Data residency and compliance vary by region and need tracking. | [Nygard](nygard/regions-near-users.md) · [MADR](madr/regions-near-users.md) |
| Global, wherever services are available | We get the widest choice of services and capacity. | We must check data protection rules for every region used. | [Nygard](nygard/global.md) · [MADR](madr/global.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/hosting-regions), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
