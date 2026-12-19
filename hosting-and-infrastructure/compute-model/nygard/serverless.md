# Run workloads as serverless functions

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we run application workloads?

How workloads are run affects deployment, scaling, cost and the skills a team needs. Agreeing a default compute model lets teams share pipelines, monitoring and runbooks.

**Options considered:**

- Containers on Kubernetes
- Managed container service
- Serverless functions (chosen)
- Platform as a service
- Virtual machines

## Decision

We will run workloads as serverless functions.

_Add the reasons this answer fits your organization._

## Consequences

- We pay per use and scale automatically, with little infrastructure to manage.
- Cold starts, execution limits and provider-specific triggers shape the design.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/compute-model).
