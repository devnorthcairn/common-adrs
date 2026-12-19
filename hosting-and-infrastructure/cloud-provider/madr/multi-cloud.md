---
status: accepted
date: YYYY-MM-DD
---

# Use more than one cloud provider

## Context and Problem Statement

Which cloud provider should we use?

Most new systems are hosted on a public cloud platform, and the choice of provider shapes the managed services, skills and contracts available. A shared default stops each team choosing separately and fragmenting operations, security and cost management.

## Considered Options

* Amazon Web Services
* Microsoft Azure
* Google Cloud
* Oracle Cloud
* More than one provider

## Decision Outcome

Chosen option: "More than one provider", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we can pick the best service per workload and reduce reliance on one vendor
* Bad, because we run several sets of tooling, skills, security policies and bills
* Bad, because cross-provider networking and data transfer add cost and complexity

## Pros and Cons of the Options

### Amazon Web Services

* Good, because we get the broadest range of managed services and regions
* Bad, because skills, tooling and cost management are built around AWS
* Bad, because moving workloads to another provider later will take real effort

### Microsoft Azure

* Good, because we integrate closely with Microsoft 365, Entra ID and existing Microsoft licensing
* Bad, because skills, tooling and cost management are built around Azure
* Bad, because moving workloads to another provider later will take real effort

### Google Cloud

* Good, because we get strong data, analytics and Kubernetes services
* Bad, because skills, tooling and cost management are built around Google Cloud
* Bad, because moving workloads to another provider later will take real effort

### Oracle Cloud

* Good, because Oracle databases and licenses run well with fewer licensing surprises
* Bad, because the wider ecosystem of third-party tools and skills is smaller

### More than one provider

* Good, because we can pick the best service per workload and reduce reliance on one vendor
* Bad, because we run several sets of tooling, skills, security policies and bills
* Bad, because cross-provider networking and data transfer add cost and complexity

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/cloud-provider).
