# How should we organize cloud accounts or subscriptions?

How cloud accounts or subscriptions are divided sets the boundaries for security, billing and quotas. Changing the structure later means moving resources, so it is worth agreeing early.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| One per environment | Production is isolated from development and test. | Teams share accounts, so their costs and permissions mix. | [Nygard](nygard/per-environment.md) · [MADR](madr/per-environment.md) |
| One per workload and environment | We get strong isolation, clear costs and a small blast radius. | We need automation and a landing zone to manage many accounts. | [Nygard](nygard/per-workload-environment.md) · [MADR](madr/per-workload-environment.md) |
| One per team | Teams have autonomy and clear ownership of costs. | Production and non-production may share an account unless split further. | [Nygard](nygard/per-team.md) · [MADR](madr/per-team.md) |
| A single shared account | It is simple to start with and manage. | Permissions, costs and incidents are hard to separate as we grow. | [Nygard](nygard/single-account.md) · [MADR](madr/single-account.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/cloud-account-structure), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
