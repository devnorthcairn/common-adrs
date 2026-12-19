# Run workloads on virtual machines

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run application workloads?

How workloads are run affects deployment, scaling, cost and the skills a team needs. Agreeing a default compute model lets teams share pipelines, monitoring and runbooks.

**Options considered:**

- Containers on Kubernetes
- Managed container service
- Serverless functions
- Platform as a service
- Virtual machines (chosen)

## Decision

We will run workloads on virtual machines.

_Add the reasons this answer fits your organization._

## Consequences

- We keep full control of the operating system and runtime.
- We own patching, scaling and resilience for every machine.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/compute-model).
