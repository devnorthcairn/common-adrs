# Which platform should run our on-premises virtual machines?

On-premises workloads need a virtualization platform for resilience and efficient use of hardware. The choice affects licensing, skills and how easily workloads can move to or from the cloud.

## The usual answers

| Answer | Upside | Watch out | ADR |
| --- | --- | --- | --- |
| VMware vSphere | We get a mature platform with broad tooling and skills. | Licensing changes have made costs harder to predict. | [Nygard](nygard/vmware.md) · [MADR](madr/vmware.md) |
| Microsoft Hyper-V | It fits Windows Server licensing and Microsoft management tools. | Its third-party ecosystem is smaller than VMware's. | [Nygard](nygard/hyper-v.md) · [MADR](madr/hyper-v.md) |
| Azure Local | On-premises machines are managed through Azure alongside cloud resources. | It needs validated hardware and an Azure subscription. | [Nygard](nygard/azure-local.md) · [MADR](madr/azure-local.md) |
| Nutanix | Compute and storage are managed together as one system. | It ties hardware and software choices to the Nutanix ecosystem. | [Nygard](nygard/nutanix.md) · [MADR](madr/nutanix.md) |
| Proxmox VE | We avoid license fees with an open-source platform. | Enterprise support and integrations are more limited. | [Nygard](nygard/proxmox.md) · [MADR](madr/proxmox.md) |

Copy the ADR for the answer your team chose into your repository, set the date and add your reasons.

This question is also in the [Decided ADR library](https://decisionrecords.app/adr/on-premises-virtualization), where your team can rank the answers together and get the ADR drafted from the result.

[All questions](../../README.md) · [Hosting and infrastructure](../README.md)
