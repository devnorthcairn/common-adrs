---
status: accepted
date: YYYY-MM-DD
---

# Automate business workflows with a SaaS automation service

## Context and Problem Statement

What should we use to automate business workflows?

Automating repetitive business tasks saves time, but unmanaged automations become hidden dependencies. A shared tool keeps them visible, secure and owned.

## Considered Options

* Power Automate
* A SaaS automation service
* n8n
* Custom services

## Decision Outcome

Chosen option: "A SaaS automation service", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because business users can connect SaaS apps quickly
* Bad, because costs grow with task volume, and data passes through another vendor

## Pros and Cons of the Options

### Power Automate

* Good, because flows integrate with Microsoft 365 and hundreds of connectors
* Bad, because premium connectors and governance add cost and effort

### A SaaS automation service

* Good, because business users can connect SaaS apps quickly
* Bad, because costs grow with task volume, and data passes through another vendor

### n8n

* Good, because we can self-host it and keep data in-house
* Bad, because we run, secure and upgrade it ourselves

### Custom services

* Good, because automation follows normal engineering practices
* Bad, because each workflow needs developer time

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workflow-automation).
