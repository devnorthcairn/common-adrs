---
status: accepted
date: YYYY-MM-DD
---

# Name cloud resources with our own pattern of environment and purpose

## Context and Problem Statement

How should we name cloud resources?

Consistent names make resources easy to find, secure and cost. Many resource names can't be changed after creation, so the convention needs agreeing early.

## Considered Options

* Our own pattern with environment and purpose
* The provider's recommended convention
* Rely on tags, keep names simple
* Each team chooses

## Decision Outcome

Chosen option: "Our own pattern with environment and purpose", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because anyone can tell what a resource is and where it belongs
* Bad, because the pattern must fit each resource type's naming limits

## Pros and Cons of the Options

### Our own pattern with environment and purpose

* Good, because anyone can tell what a resource is and where it belongs
* Bad, because the pattern must fit each resource type's naming limits

### The provider's recommended convention

* Good, because there is a documented standard to follow and tooling that supports it
* Bad, because it may not fit how we organize teams and products

### Rely on tags, keep names simple

* Good, because names stay short, and tags can change without recreating resources
* Bad, because tags must be enforced, or resources become hard to identify

### Each team chooses

* Good, because teams move fast without coordination
* Bad, because shared tooling, cost reports and audits struggle with mixed names

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resource-naming).
