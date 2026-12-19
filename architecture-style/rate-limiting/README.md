# How should we protect services from traffic spikes and abuse?

Without limits, a traffic spike or a misbehaving client can take a service down for everyone. Where limits sit decides how consistent and how precise they are.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Rate limits at the gateway or edge | Limits are applied before traffic reaches services and are managed centrally. | Limits can't easily reflect the cost of each operation. | [Nygard](nygard/gateway-limits.md) · [MADR](madr/gateway-limits.md) |
| Rate limits in each service | Limits can reflect what each operation costs. | Every team builds and maintains its own limits. | [Nygard](nygard/service-limits.md) · [MADR](madr/service-limits.md) |
| Queue work and shed excess load | Services stay up under heavy load, with some requests turned away. | Clients must handle rejected or delayed requests. | [Nygard](nygard/load-shedding.md) · [MADR](madr/load-shedding.md) |
| Scale to absorb it | Legitimate users are not turned away. | Abuse and spikes can drive up costs or overwhelm what can't scale. | [Nygard](nygard/rely-on-scaling.md) · [MADR](madr/rely-on-scaling.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/rate-limiting), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
