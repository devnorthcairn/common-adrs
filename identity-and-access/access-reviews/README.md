# How often should we review access to systems?

Access tends to build up as people change roles. Regular reviews remove what is no longer needed and are expected by most security standards and audits.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Quarterly | Unneeded access is removed quickly. | Reviews take regular time from managers and owners. | [Nygard](nygard/quarterly.md) · [MADR](madr/quarterly.md) |
| Twice a year | It balances effort with keeping access current. | Leftover access can last up to six months. | [Nygard](nygard/twice-yearly.md) · [MADR](madr/twice-yearly.md) |
| Annually | The effort is low. | Stale access can build up for a long time between reviews. | [Nygard](nygard/annually.md) · [MADR](madr/annually.md) |
| When people join, move or leave | Access changes as roles change. | Without periodic reviews, missed changes go unnoticed. | [Nygard](nygard/event-driven.md) · [MADR](madr/event-driven.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/access-reviews), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Identity and access](../README.md)
