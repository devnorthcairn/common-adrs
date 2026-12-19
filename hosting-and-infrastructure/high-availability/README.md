# How should critical services stay up if a server or zone fails?

High availability decides which failures users notice. Spreading across zones protects against more failures but costs more and can complicate stateful services.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Spread across availability zones | A zone failure doesn't take the service down. | It costs more and adds latency between zones. | [Nygard](nygard/multiple-zones.md) · [MADR](madr/multiple-zones.md) |
| Several instances in one location | A single server failure is survived cheaply. | A zone or site failure still takes the service down. | [Nygard](nygard/multiple-instances.md) · [MADR](madr/multiple-instances.md) |
| One instance, restored when it fails | It is the simplest and cheapest set-up. | Every failure is an outage until the restore completes. | [Nygard](nygard/single-instance.md) · [MADR](madr/single-instance.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/high-availability), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
