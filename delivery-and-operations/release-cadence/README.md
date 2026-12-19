# How often should we release to production?

Release frequency affects risk, feedback speed and how much process each release needs. Agreeing it sets expectations for teams, customers and support.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| On every merge | Changes reach users within minutes, in small, low-risk batches. | It needs strong automated tests and monitoring. | [Nygard](nygard/on-every-merge.md) · [MADR](madr/on-every-merge.md) |
| Daily or weekly | Releases are frequent and predictable. | Some changes wait for the next release. | [Nygard](nygard/daily-or-weekly.md) · [MADR](madr/daily-or-weekly.md) |
| At the end of each sprint | Releases line up with planning and demos. | Larger batches make each release riskier. | [Nygard](nygard/per-sprint.md) · [MADR](madr/per-sprint.md) |
| Scheduled releases a few times a year | Releases suit customers who need advance notice and testing. | Fixes and features wait months, and each release is large. | [Nygard](nygard/scheduled-releases.md) · [MADR](madr/scheduled-releases.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/release-cadence), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
