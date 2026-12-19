# How much should we depend on one cloud provider's services?

Provider-specific services speed up delivery but make it harder to change provider. A shared stance helps teams choose services consistently and makes the lock-in trade-off explicit.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Use their managed services freely | We build faster and run less ourselves. | Moving to another provider later would be costly. | [Nygard](nygard/native-services.md) · [MADR](madr/native-services.md) |
| Prefer portable, open technology | Workloads can move between providers or on-premises more easily. | We run and maintain more ourselves and miss some managed features. | [Nygard](nygard/portable-technology.md) · [MADR](madr/portable-technology.md) |
| Hide providers behind our own interfaces | Swapping a provider service touches less code. | The abstraction takes effort and can limit useful provider features. | [Nygard](nygard/abstraction-layer.md) · [MADR](madr/abstraction-layer.md) |
| Run critical systems on more than one provider | No single provider failure or price change can stop us. | Skills, tooling and costs roughly double for those systems. | [Nygard](nygard/multi-cloud.md) · [MADR](madr/multi-cloud.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/provider-dependence), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Architecture style](../README.md)
