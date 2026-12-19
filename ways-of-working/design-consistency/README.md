# How should we keep design consistent across products?

Consistent design makes products easier to learn and quicker to build, but keeping it consistent takes ongoing effort. The approach decides who maintains shared patterns and how much freedom teams have.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A shared design system with components | Products look and behave alike, and teams build screens faster. | The design system needs a team or owner to maintain it. | [Nygard](nygard/shared-design-system.md) · [MADR](madr/shared-design-system.md) |
| Shared guidelines without shared code | It is cheap to start and suits different technologies. | Products drift apart as each team interprets the guidelines. | [Nygard](nygard/guidelines-only.md) · [MADR](madr/guidelines-only.md) |
| Adopt a public design system | We get mature, accessible components without building them. | Our products look like many others, and customizing has limits. | [Nygard](nygard/public-design-system.md) · [MADR](madr/public-design-system.md) |
| Each product designs independently | Each product fits its users without coordination. | Users moving between products face different patterns. | [Nygard](nygard/independent.md) · [MADR](madr/independent.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/design-consistency), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
