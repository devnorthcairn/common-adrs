# Run on-premises virtual machines on Azure Local

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should run our on-premises virtual machines?

On-premises workloads need a virtualization platform for resilience and efficient use of hardware. The choice affects licensing, skills and how easily workloads can move to or from the cloud.

**Options considered:**

- VMware vSphere
- Microsoft Hyper-V
- Azure Local (chosen)
- Nutanix
- Proxmox VE

## Decision

We will run on-premises virtual machines on Azure Local.

_Add the reasons this answer fits your organization._

## Consequences

- On-premises machines are managed through Azure alongside cloud resources.
- It needs validated hardware and an Azure subscription.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-premises-virtualization).
