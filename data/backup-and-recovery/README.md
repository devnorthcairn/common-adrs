# How should we back up and recover data?

Data can be lost through mistakes, outages or attacks. Agreeing how data is backed up and restored sets realistic recovery times and makes sure restores are tested before they are needed.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Provider-managed point-in-time restore | Recovery to any recent moment is built in and needs little effort. | Retention is limited to the provider's window, and a whole-account failure is not covered. | [Nygard](nygard/managed-point-in-time.md) · [MADR](madr/managed-point-in-time.md) |
| Scheduled backups to separate storage | Backups survive a compromised or deleted primary account. | We must test restores regularly and manage retention ourselves. | [Nygard](nygard/scheduled-separate-storage.md) · [MADR](madr/scheduled-separate-storage.md) |
| Replicated standby with failover | We can recover from an outage within minutes. | Replication copies mistakes and deletions too, so it doesn't replace backups. | [Nygard](nygard/replicated-standby.md) · [MADR](madr/replicated-standby.md) |
| Point-in-time restore plus isolated backups | We cover both everyday mistakes and serious incidents such as ransomware. | We pay for two mechanisms and must test both. | [Nygard](nygard/combined.md) · [MADR](madr/combined.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/backup-and-recovery), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Data](../README.md)
