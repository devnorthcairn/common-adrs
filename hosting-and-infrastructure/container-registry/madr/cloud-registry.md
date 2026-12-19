---
status: accepted
date: YYYY-MM-DD
---

# Store container images in our cloud provider's registry

## Context and Problem Statement

Where should we store container images?

Container images need a trusted, available place to live between build and deployment. A shared registry makes scanning, signing and retention policies consistent.

## Considered Options

* Our cloud provider's registry
* GitHub Container Registry
* Docker Hub
* Self-hosted registry

## Decision Outcome

Chosen option: "Our cloud provider's registry", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because images sit close to where they run, with native access control
* Bad, because workloads on other platforms need extra credentials to pull images

## Pros and Cons of the Options

### Our cloud provider's registry

* Good, because images sit close to where they run, with native access control
* Bad, because workloads on other platforms need extra credentials to pull images

### GitHub Container Registry

* Good, because images live next to the code and pipelines that build them
* Bad, because pulling into production needs tokens managed outside the cloud

### Docker Hub

* Good, because it is widely supported and easy to start with
* Bad, because pull limits and plan pricing apply

### Self-hosted registry

* Good, because we control storage, scanning and replication
* Bad, because we own its availability, which every deployment depends on

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/container-registry).
