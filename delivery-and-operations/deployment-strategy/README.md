# How should we release new versions to production?

How a new version reaches production decides the risk of downtime and how quickly a bad release can be undone. Agreeing a default helps teams build the right automation and monitoring.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Rolling update | Instances are replaced gradually with no extra environment needed. | Old and new versions run side by side during the release. | [Nygard](nygard/rolling.md) · [MADR](madr/rolling.md) |
| Blue-green | We switch traffic in one step and can switch back instantly. | We need capacity for two full environments during a release. | [Nygard](nygard/blue-green.md) · [MADR](madr/blue-green.md) |
| Canary | A small share of users sees the change first, limiting the impact of problems. | We need good monitoring and traffic routing to judge each step. | [Nygard](nygard/canary.md) · [MADR](madr/canary.md) |
| Scheduled maintenance window | Releases are simple and predictable. | Users see downtime, and changes wait for the next window. | [Nygard](nygard/maintenance-window.md) · [MADR](madr/maintenance-window.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/deployment-strategy), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
