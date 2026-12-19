# How should we keep an audit trail of who did what?

An audit trail shows who did what and when, for security investigations, compliance and resolving disputes. What is recorded, how long it is kept and who can change it decide whether it can be trusted.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A central, tamper-evident audit log | Investigations and audits can rely on a complete, trustworthy record. | Every system must send consistent events, and the log needs its own access controls. | [Nygard](nygard/central-tamper-evident.md) · [MADR](madr/central-tamper-evident.md) |
| The platform's built-in activity logs | Administrative actions are captured with little effort. | Actions inside our own applications aren't recorded. | [Nygard](nygard/platform-logs.md) · [MADR](madr/platform-logs.md) |
| Each application keeps its own | Each application records what matters for its domain. | Following one person's actions across systems is slow. | [Nygard](nygard/per-application.md) · [MADR](madr/per-application.md) |
| Ordinary application logs | There is nothing extra to build. | Logs can be changed or deleted and are often kept too briefly for audits. | [Nygard](nygard/application-logs.md) · [MADR](madr/application-logs.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/audit-logging), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Security](../README.md)
