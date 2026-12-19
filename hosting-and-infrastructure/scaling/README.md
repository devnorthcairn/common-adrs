# How should applications scale to meet demand?

Scaling affects performance under load and what we pay when it is quiet. Automatic scaling needs applications designed for it, so the choice also shapes how they are built.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Automatically on load | Capacity follows demand and cost falls when it is quiet. | Apps must start quickly and run as several instances, and limits stop runaway costs. | [Nygard](nygard/autoscale.md) · [MADR](madr/autoscale.md) |
| On a schedule for known peaks | Predictable peaks are covered without surprises. | Unexpected spikes are not handled. | [Nygard](nygard/scheduled.md) · [MADR](madr/scheduled.md) |
| Provision for peak all the time | Performance is predictable and there is little to manage. | We pay for unused capacity most of the time. | [Nygard](nygard/provision-for-peak.md) · [MADR](madr/provision-for-peak.md) |
| Manually when needed | There is no automation to build or tune. | Someone has to notice and react, often after users are affected. | [Nygard](nygard/manual.md) · [MADR](madr/manual.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/scaling), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
