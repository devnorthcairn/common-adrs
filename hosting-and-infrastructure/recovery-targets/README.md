# How quickly should critical systems recover, and how much data can we lose?

Recovery time (RTO) and recovery point (RPO) targets decide how much to spend on backups, replication and standby capacity. Agreeing them up front means recovery plans match what the business needs.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Minutes, with almost no data lost | Users barely notice an outage. | It needs replication across sites, automation and regular testing, which is costly. | [Nygard](nygard/minutes-near-zero.md) · [MADR](madr/minutes-near-zero.md) |
| Within an hour, losing minutes of data | Outages are short and data loss is small. | It needs a standby environment and practiced recovery steps. | [Nygard](nygard/within-an-hour.md) · [MADR](madr/within-an-hour.md) |
| Within a day, losing hours of data | Recovery can rely on backups, which keeps costs down. | A serious failure means a day of disruption and some work redone. | [Nygard](nygard/within-a-day.md) · [MADR](madr/within-a-day.md) |
| Best effort, no formal target | There is no extra cost or process. | Nobody can say how long an outage will last or what will be lost. | [Nygard](nygard/best-effort.md) · [MADR](madr/best-effort.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/recovery-targets), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
