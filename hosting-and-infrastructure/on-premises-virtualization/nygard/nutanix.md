# Run on-premises virtual machines on Nutanix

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
- Nutanix (chosen)
- Proxmox VE

## Decision

We will run on-premises virtual machines on Nutanix.

_Add the reasons this answer fits your organization._

## Consequences

- Compute and storage are managed together as one system.
- It ties hardware and software choices to the Nutanix ecosystem.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/on-premises-virtualization).
