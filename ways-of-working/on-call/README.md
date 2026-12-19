# How should we organize on-call support?

On-call decides who responds when production breaks and how quickly. It affects reliability, cost and staff wellbeing, and often has contractual or employment implications.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Each team runs its own rota | The people who know the system respond, and fixes reach the code quickly. | Small teams find out-of-hours cover tiring and need fair rotas and pay. | [Nygard](nygard/team-rota.md) · [MADR](madr/team-rota.md) |
| A central operations or SRE team | Developers are spared out-of-hours work, and response is consistent. | Responders need good runbooks and escalation to the owning team. | [Nygard](nygard/operations-team.md) · [MADR](madr/operations-team.md) |
| Follow the sun across time zones | Nobody is woken at night. | It needs teams in several time zones and careful handovers. | [Nygard](nygard/follow-the-sun.md) · [MADR](madr/follow-the-sun.md) |
| Business hours only | There is no out-of-hours burden on staff. | Problems outside business hours wait until the next working day. | [Nygard](nygard/business-hours.md) · [MADR](madr/business-hours.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/on-call), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
