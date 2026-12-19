# How should we handle changes that would cause downtime?

Planned downtime affects users, support teams and anyone with service commitments. A shared approach sets expectations and shapes how deployments and database changes are designed.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Zero-downtime changes only | Users are never interrupted by planned work. | Deployments and database changes need more careful design. | [Nygard](nygard/zero-downtime.md) · [MADR](madr/zero-downtime.md) |
| Regular maintenance windows | Users know when to expect disruption. | Changes wait for the next window, and windows often fall out of hours. | [Nygard](nygard/scheduled-windows.md) · [MADR](madr/scheduled-windows.md) |
| Agree downtime for each change | Downtime is only taken when it is needed. | Each change needs scheduling and communication. | [Nygard](nygard/agreed-per-change.md) · [MADR](madr/agreed-per-change.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/maintenance-windows), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
