# How should we model data for analytics?

The modeling approach decides how understandable, consistent and maintainable analytics data is. A shared approach helps analysts and engineers work on the same models.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Dimensional (star schemas) | Reports are fast and easy for analysts to understand. | Changing source systems need careful mapping into dimensions. | [Nygard](nygard/dimensional.md) · [MADR](madr/dimensional.md) |
| Medallion layers (bronze, silver, gold) | Raw, cleaned and business-ready data are clearly separated. | Layers can multiply storage and pipeline effort. | [Nygard](nygard/medallion.md) · [MADR](madr/medallion.md) |
| Data Vault | History is kept in full, and new sources are added easily. | Models are complex and still need marts on top for reporting. | [Nygard](nygard/data-vault.md) · [MADR](madr/data-vault.md) |
| Wide denormalized tables | Queries are simple, and modern warehouses handle them well. | The same logic tends to be repeated across tables. | [Nygard](nygard/wide-tables.md) · [MADR](madr/wide-tables.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/data-modelling-approach), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
