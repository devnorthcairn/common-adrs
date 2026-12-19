# Run workloads on a platform-as-a-service web host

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
- Platform as a service (chosen)
- Virtual machines

## Decision

We will run workloads on a platform-as-a-service web host.

_Add the reasons this answer fits your organization._

## Consequences

- We deploy code straight to a managed web platform with built-in scaling and TLS.
- We have less control over the runtime than with containers or virtual machines.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/compute-model).
