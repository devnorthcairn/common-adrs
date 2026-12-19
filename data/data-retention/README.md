# How long should we keep personal and operational data?

Keeping data longer than needed adds cost and privacy risk, while deleting it too soon can break legal or business requirements. A clear retention rule gives systems something concrete to implement.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A retention schedule per data category | Retention matches legal and business needs for each kind of data. | Systems must support deleting or archiving data automatically. | [Nygard](nygard/per-category-schedule.md) · [MADR](madr/per-category-schedule.md) |
| One fixed period for everything | It is simple to explain and implement. | Some data is kept longer than necessary, and some not long enough. | [Nygard](nygard/fixed-period.md) · [MADR](madr/fixed-period.md) |
| Keep until someone asks for deletion | Nothing is lost by accident. | Storage grows, and holding personal data indefinitely can breach data protection law. | [Nygard](nygard/keep-until-requested.md) · [MADR](madr/keep-until-requested.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/data-retention), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
