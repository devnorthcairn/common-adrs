---
status: accepted
date: YYYY-MM-DD
---

# Run on-premises virtual machines on Azure Local

## Context and Problem Statement

Which platform should run our on-premises virtual machines?

On-premises workloads need a virtualization platform for resilience and efficient use of hardware. The choice affects licensing, skills and how easily workloads can move to or from the cloud.

## Considered Options

* VMware vSphere
* Microsoft Hyper-V
* Azure Local
* Nutanix
* Proxmox VE

## Decision Outcome

Chosen option: "Azure Local", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because on-premises machines are managed through Azure alongside cloud resources
* Bad, because it needs validated hardware and an Azure subscription

## Pros and Cons of the Options

### VMware vSphere

* Good, because we get a mature platform with broad tooling and skills
* Bad, because licensing changes have made costs harder to predict

### Microsoft Hyper-V

* Good, because it fits Windows Server licensing and Microsoft management tools
* Bad, because its third-party ecosystem is smaller than VMware's

### Azure Local

* Good, because on-premises machines are managed through Azure alongside cloud resources
* Bad, because it needs validated hardware and an Azure subscription

### Nutanix

* Good, because compute and storage are managed together as one system
* Bad, because it ties hardware and software choices to the Nutanix ecosystem

### Proxmox VE

* Good, because we avoid license fees with an open-source platform
* Bad, because enterprise support and integrations are more limited

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-premises-virtualization).
