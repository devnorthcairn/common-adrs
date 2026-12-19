# Run workloads on a managed container service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run application workloads?

How workloads are run affects deployment, scaling, cost and the skills a team needs. Agreeing a default compute model lets teams share pipelines, monitoring and runbooks.

**Options considered:**

- Containers on Kubernetes
- Managed container service (chosen)
- Serverless functions
- Platform as a service
- Virtual machines

## Decision

We will run workloads on a managed container service.

_Add the reasons this answer fits your organization._

## Consequences

- We deploy containers without managing a cluster.
- We accept the provider's limits on networking, scaling and configuration.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/compute-model).
