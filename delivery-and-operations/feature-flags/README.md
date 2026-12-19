# How should we turn features on and off without deploying?

Feature flags separate releasing code from turning features on, making releases safer and enabling gradual rollouts. A shared approach keeps flags visible and stops old ones piling up.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| A feature flag service | We get targeting, gradual rollouts and audit history. | It is another subscription, and flags must be cleaned up after use. | [Nygard](nygard/managed-flag-service.md) · [MADR](madr/managed-flag-service.md) |
| Our cloud provider's configuration service | Flags sit alongside other configuration with native access control. | Targeting and experimentation features are basic. | [Nygard](nygard/cloud-app-config.md) · [MADR](madr/cloud-app-config.md) |
| An open-source flag server | We avoid license fees and keep data in-house. | We run and secure the server ourselves. | [Nygard](nygard/open-source-flags.md) · [MADR](madr/open-source-flags.md) |
| Flags in configuration files | It is simple, with nothing extra to run. | Changing a flag means a redeploy or restart. | [Nygard](nygard/config-file-flags.md) · [MADR](madr/config-file-flags.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/feature-flags), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
