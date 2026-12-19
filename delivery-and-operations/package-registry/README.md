# Where should we publish and cache shared code packages?

Shared libraries need a private place to live, and caching public packages protects builds from outages and supply chain attacks. A shared registry keeps this consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| GitHub Packages | Packages sit next to the code with the same permissions. | Caching public packages from upstream sources is limited. | [Nygard](nygard/github-packages.md) · [MADR](madr/github-packages.md) |
| Azure Artifacts | We get private feeds with upstream caching for public packages. | It works best alongside Azure DevOps. | [Nygard](nygard/azure-artifacts.md) · [MADR](madr/azure-artifacts.md) |
| Artifactory or Nexus | One repository manager covers every package type, with upstream caching. | We run it or pay for the hosted version. | [Nygard](nygard/artifactory-nexus.md) · [MADR](madr/artifactory-nexus.md) |
| Public registries only | There's nothing extra to run. | Builds depend on public registries, and private packages need another home. | [Nygard](nygard/public-registries-only.md) · [MADR](madr/public-registries-only.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/package-registry), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Delivery and operations](../README.md)
