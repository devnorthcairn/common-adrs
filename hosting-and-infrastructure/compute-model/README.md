# How should we run application workloads?

How workloads are run affects deployment, scaling, cost and the skills a team needs. Agreeing a default compute model lets teams share pipelines, monitoring and runbooks.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| Containers on Kubernetes | We get portable, consistent deployments across environments and providers. | Operating Kubernetes needs dedicated platform skills, even when the cluster is managed. | [Nygard](nygard/kubernetes.md) · [MADR](madr/kubernetes.md) |
| Managed container service | We deploy containers without managing a cluster. | We accept the provider's limits on networking, scaling and configuration. | [Nygard](nygard/managed-containers.md) · [MADR](madr/managed-containers.md) |
| Serverless functions | We pay per use and scale automatically, with little infrastructure to manage. | Cold starts, execution limits and provider-specific triggers shape the design. | [Nygard](nygard/serverless.md) · [MADR](madr/serverless.md) |
| Platform as a service | We deploy code straight to a managed web platform with built-in scaling and TLS. | We have less control over the runtime than with containers or virtual machines. | [Nygard](nygard/paas.md) · [MADR](madr/paas.md) |
| Virtual machines | We keep full control of the operating system and runtime. | We own patching, scaling and resilience for every machine. | [Nygard](nygard/virtual-machines.md) · [MADR](madr/virtual-machines.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/compute-model), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
