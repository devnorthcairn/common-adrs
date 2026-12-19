# How should we choose between building and buying software?

Build or buy decisions shape cost, control and where engineering time goes for years. A shared default saves repeating the same debate for every new need.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Buy unless it sets us apart | Engineering time goes on what makes us different. | We depend on vendors' roadmaps, pricing and data handling. | [Nygard](nygard/buy-first.md) · [MADR](madr/buy-first.md) |
| Open source first | We avoid license fees and can change the code. | We take on running, upgrading and securing it ourselves. | [Nygard](nygard/open-source-first.md) · [MADR](madr/open-source-first.md) |
| Build unless there is a clear reason to buy | We control features, data and the roadmap. | Building and maintaining it takes engineering time away from other work. | [Nygard](nygard/build-first.md) · [MADR](madr/build-first.md) |
| Assess each case against agreed criteria | Each choice fits its situation and the reasoning is consistent. | Each assessment takes time, and the criteria need maintaining. | [Nygard](nygard/assess-against-criteria.md) · [MADR](madr/assess-against-criteria.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/build-or-buy), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
