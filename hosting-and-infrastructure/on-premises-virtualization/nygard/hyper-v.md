# Run on-premises virtual machines on Hyper-V

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should run our on-premises virtual machines?

On-premises workloads need a virtualization platform for resilience and efficient use of hardware. The choice affects licensing, skills and how easily workloads can move to or from the cloud.

**Options considered:**

- VMware vSphere
- Microsoft Hyper-V (chosen)
- Azure Local
- Nutanix
- Proxmox VE

## Decision

We will run on-premises virtual machines on Hyper-V.

_Add the reasons this answer fits your organization._

## Consequences

- It fits Windows Server licensing and Microsoft management tools.
- Its third-party ecosystem is smaller than VMware's.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-premises-virtualization).
