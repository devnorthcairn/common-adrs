# How often should our systems be penetration tested?

Penetration tests find weaknesses that automated tools miss, and customers often ask for evidence of them. Agreeing the frequency sets the budget and the assurance offered.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Annually and after major changes | Customers and auditors get the evidence they usually ask for. | Weaknesses introduced between tests can go unnoticed. | [Nygard](nygard/annual-and-major-change.md) · [MADR](madr/annual-and-major-change.md) |
| Continuously, with a bug bounty or testing service | Issues are found throughout the year. | It needs a process to triage a steady flow of reports. | [Nygard](nygard/continuous.md) · [MADR](madr/continuous.md) |
| Before launching new systems only | Major new risks are caught before exposure. | Existing systems aren't retested as they change. | [Nygard](nygard/before-launch.md) · [MADR](madr/before-launch.md) |
| Automated scanning only | It is cheap and frequent. | Logic flaws and chained attacks are missed. | [Nygard](nygard/automated-scanning-only.md) · [MADR](madr/automated-scanning-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/penetration-testing), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
