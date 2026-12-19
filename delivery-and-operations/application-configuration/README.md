# Where should applications get their configuration?

Configuration that differs between environments needs a clear home, kept separate from secrets. A shared approach makes settings easy to find, change and audit.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Environment variables set by the platform | It is simple and works everywhere. | Changes usually need a restart, and values are scattered across services. | [Nygard](nygard/environment-variables.md) · [MADR](madr/environment-variables.md) |
| A central configuration service | Settings are managed in one place and can change without redeploying. | Applications depend on the service at start-up. | [Nygard](nygard/config-service.md) · [MADR](madr/config-service.md) |
| Configuration files in the repository | Changes are versioned and reviewed like code. | Every change needs a deployment, and secrets must be kept out. | [Nygard](nygard/files-in-repo.md) · [MADR](madr/files-in-repo.md) |
| Kubernetes ConfigMaps | Configuration is managed alongside deployments. | It only applies to workloads on Kubernetes. | [Nygard](nygard/kubernetes-configmaps.md) · [MADR](madr/kubernetes-configmaps.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/application-configuration), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
