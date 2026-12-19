# Run workloads as containers on Kubernetes

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run application workloads?

How workloads are run affects deployment, scaling, cost and the skills a team needs. Agreeing a default compute model lets teams share pipelines, monitoring and runbooks.

**Options considered:**

- Containers on Kubernetes (chosen)
- Managed container service
- Serverless functions
- Platform as a service
- Virtual machines

## Decision

We will run workloads as containers on Kubernetes.

_Add the reasons this answer fits your organization._

## Consequences

- We get portable, consistent deployments across environments and providers.
- Operating Kubernetes needs dedicated platform skills, even when the cluster is managed.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/compute-model).
