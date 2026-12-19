# Which tool should we use for dashboards and reports?

A single BI tool gives people one place to find trusted figures and keeps metric definitions consistent. It also affects licensing and how widely reports can be shared.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Power BI | It integrates with Microsoft 365 and is affordable at scale. | Advanced modelling needs specialist skills, and sharing depends on licenses. | [Nygard](nygard/power-bi.md) · [MADR](madr/power-bi.md) |
| Tableau | We get strong visual analysis and a large community. | Licenses cost more per user. | [Nygard](nygard/tableau.md) · [MADR](madr/tableau.md) |
| Looker | A central semantic model keeps metrics consistent. | It needs modelling effort before people can explore data. | [Nygard](nygard/looker.md) · [MADR](madr/looker.md) |
| Qlik | Its associative engine makes it easy to explore connections in data. | Skills are less common than for the larger tools. | [Nygard](nygard/qlik.md) · [MADR](madr/qlik.md) |
| Open-source BI tool | We avoid per-user license fees. | We run and secure it ourselves, with fewer enterprise features. | [Nygard](nygard/open-source-bi.md) · [MADR](madr/open-source-bi.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/bi-tool), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
