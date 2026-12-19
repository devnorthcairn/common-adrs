# Run on-premises virtual machines on Proxmox VE

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which platform should run our on-premises virtual machines?

On-premises workloads need a virtualization platform for resilience and efficient use of hardware. The choice affects licensing, skills and how easily workloads can move to or from the cloud.

**Options considered:**

- VMware vSphere
- Microsoft Hyper-V
- Azure Local
- Nutanix
- Proxmox VE (chosen)

## Decision

We will run on-premises virtual machines on Proxmox VE.

_Add the reasons this answer fits your organization._

## Consequences

- We avoid license fees with an open-source platform.
- Enterprise support and integrations are more limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-premises-virtualization).
