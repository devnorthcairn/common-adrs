# How should we make time for technical debt?

Technical debt slows delivery and raises risk if it is never addressed, but time spent on it is time not spent on features. A shared approach makes the trade-off explicit.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A fixed share of each sprint | Debt is paid down steadily and predictably. | The share can be squeezed under delivery pressure unless protected. | [Nygard](nygard/fixed-share.md) · [MADR](madr/fixed-share.md) |
| Dedicated debt sprints | Larger debt items get focused time. | Debt builds up between those sprints. | [Nygard](nygard/debt-sprints.md) · [MADR](madr/debt-sprints.md) |
| Fix it as part of feature work | Code improves where it is actively changed. | Debt in code nobody is changing is never addressed. | [Nygard](nygard/as-part-of-features.md) · [MADR](madr/as-part-of-features.md) |
| Prioritized in the backlog like any work | Debt competes openly with features on value. | Its value is hard to express, so it tends to lose. | [Nygard](nygard/prioritized-backlog.md) · [MADR](madr/prioritized-backlog.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/technical-debt), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
