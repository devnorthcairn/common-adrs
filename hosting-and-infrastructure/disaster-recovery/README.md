# How should we recover if we lose a whole region or data center?

Losing a region or data center is rare but long and disruptive. The approach decides recovery time, ongoing cost and how much complexity the team takes on.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Run in two regions at once | Losing a region causes little or no outage. | It roughly doubles running costs, and data must stay consistent across regions. | [Nygard](nygard/active-active.md) · [MADR](madr/active-active.md) |
| Warm standby in a second region | Recovery takes minutes to hours by scaling up the standby. | The standby costs money and must be kept in step with production. | [Nygard](nygard/warm-standby.md) · [MADR](madr/warm-standby.md) |
| Restore from backups in another region | Ongoing cost is low. | Recovery takes hours or days and needs a rehearsed, automated rebuild. | [Nygard](nygard/restore-from-backup.md) · [MADR](madr/restore-from-backup.md) |
| Wait for the region and rebuild there | There is no cost for a second region. | An outage lasts as long as the provider's. | [Nygard](nygard/rebuild-in-place.md) · [MADR](madr/rebuild-in-place.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/disaster-recovery), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
