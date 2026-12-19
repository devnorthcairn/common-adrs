---
status: accepted
date: YYYY-MM-DD
---

# Run workloads on a platform-as-a-service web host

## Context and Problem Statement

How should we run application workloads?

How workloads are run affects deployment, scaling, cost and the skills a team needs. Agreeing a default compute model lets teams share pipelines, monitoring and runbooks.

## Considered Options

* Containers on Kubernetes
* Managed container service
* Serverless functions
* Platform as a service
* Virtual machines

## Decision Outcome

Chosen option: "Platform as a service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we deploy code straight to a managed web platform with built-in scaling and TLS
* Bad, because we have less control over the runtime than with containers or virtual machines

## Pros and Cons of the Options

### Containers on Kubernetes

* Good, because we get portable, consistent deployments across environments and providers
* Bad, because operating Kubernetes needs dedicated platform skills, even when the cluster is managed

### Managed container service

* Good, because we deploy containers without managing a cluster
* Bad, because we accept the provider's limits on networking, scaling and configuration

### Serverless functions

* Good, because we pay per use and scale automatically, with little infrastructure to manage
* Bad, because cold starts, execution limits and provider-specific triggers shape the design

### Platform as a service

* Good, because we deploy code straight to a managed web platform with built-in scaling and TLS
* Bad, because we have less control over the runtime than with containers or virtual machines

### Virtual machines

* Good, because we keep full control of the operating system and runtime
* Bad, because we own patching, scaling and resilience for every machine

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/compute-model).
