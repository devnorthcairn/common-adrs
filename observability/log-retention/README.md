# How long should we keep logs and telemetry?

Logs are essential for investigations but grow quickly and may contain personal data. A shared retention rule balances cost, privacy and the ability to look back.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| About 30 days | Costs stay low, and recent incidents can be investigated. | Older events can't be investigated or audited. | [Nygard](nygard/thirty-days.md) · [MADR](madr/thirty-days.md) |
| About 90 days | Most investigations and trend analysis are covered. | Costs are higher, especially for verbose logs. | [Nygard](nygard/ninety-days.md) · [MADR](madr/ninety-days.md) |
| Recent logs hot, older logs archived | Long retention is affordable. | Searching archived logs is slow and may cost extra. | [Nygard](nygard/tiered.md) · [MADR](madr/tiered.md) |
| A year or more for security and audit logs | Investigations and audits can look back far enough. | Storage costs and personal data in logs need managing. | [Nygard](nygard/one-year-plus.md) · [MADR](madr/one-year-plus.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/log-retention), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Observability](../README.md)
