# How should we buy cloud capacity?

Cloud providers discount capacity that is committed in advance or can be interrupted. Matching how capacity is bought to how workloads behave can cut costs substantially.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Pay as you go | There is no commitment, so we can change direction freely. | It is the most expensive rate for steady workloads. | [Nygard](nygard/pay-as-you-go.md) · [MADR](madr/pay-as-you-go.md) |
| Commit for steady workloads | Steady workloads cost significantly less. | We pay for the commitment even if usage falls or plans change. | [Nygard](nygard/commitments.md) · [MADR](madr/commitments.md) |
| Spot capacity for interruptible work | Batch and fault-tolerant work runs at a deep discount. | Instances can be taken away at short notice, so work must cope with that. | [Nygard](nygard/spot.md) · [MADR](madr/spot.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/cloud-capacity-purchasing), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
