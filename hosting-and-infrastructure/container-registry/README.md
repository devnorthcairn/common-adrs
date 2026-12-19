# Where should we store container images?

Container images need a trusted, available place to live between build and deployment. A shared registry makes scanning, signing and retention policies consistent.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Our cloud provider's registry | Images sit close to where they run, with native access control. | Workloads on other platforms need extra credentials to pull images. | [Nygard](nygard/cloud-registry.md) · [MADR](madr/cloud-registry.md) |
| GitHub Container Registry | Images live next to the code and pipelines that build them. | Pulling into production needs tokens managed outside the cloud. | [Nygard](nygard/github-packages.md) · [MADR](madr/github-packages.md) |
| Docker Hub | It is widely supported and easy to start with. | Pull limits and plan pricing apply. | [Nygard](nygard/docker-hub.md) · [MADR](madr/docker-hub.md) |
| Self-hosted registry | We control storage, scanning and replication. | We own its availability, which every deployment depends on. | [Nygard](nygard/self-hosted-registry.md) · [MADR](madr/self-hosted-registry.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/container-registry), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
