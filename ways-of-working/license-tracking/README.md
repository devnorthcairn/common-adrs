# How should we track software licenses and subscriptions?

Untracked licenses and subscriptions lead to wasted spend, missed renewals and audit risk. Knowing what is in use also helps security and offboarding.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A software asset or SaaS management tool | Spend, renewals and unused seats are visible in one place. | The tool costs money and needs integrations to stay accurate. | [Nygard](nygard/management-tool.md) · [MADR](madr/management-tool.md) |
| Through procurement and finance records | Purchases are tracked without a new tool. | Free trials and card purchases slip through, and usage isn't visible. | [Nygard](nygard/procurement-records.md) · [MADR](madr/procurement-records.md) |
| A central register kept by IT | One team knows what we have and when it renews. | The register is only as good as what people tell IT. | [Nygard](nygard/central-register.md) · [MADR](madr/central-register.md) |
| Each team tracks its own | Teams buy what they need without waiting. | Duplicate tools and forgotten renewals are common. | [Nygard](nygard/team-owned.md) · [MADR](madr/team-owned.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/license-tracking), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Ways of working](../README.md)
