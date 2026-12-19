---
status: accepted
date: YYYY-MM-DD
---

# Count work as done once it is released and checked in production

## Context and Problem Statement

When should work count as done?

A shared definition of done stops work being reported as finished when it still needs testing, deployment or checking. It also makes progress comparable across teams.

## Considered Options

* Merged after review and tests
* Deployed to a test environment
* Deployed to production
* Released and checked in production

## Decision Outcome

Chosen option: "Released and checked in production", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because done means the change is working for users, not just shipped
* Bad, because items stay open longer while monitoring and checks happen

## Pros and Cons of the Options

### Merged after review and tests

* Good, because done is quick to reach and easy to check
* Bad, because work can be done but still not usable by anyone

### Deployed to a test environment

* Good, because others can try the work before it reaches users
* Bad, because problems that only show in production are found later

### Deployed to production

* Good, because done means users can get the change
* Bad, because teams need a reliable path to production to finish anything

### Released and checked in production

* Good, because done means the change is working for users, not just shipped
* Bad, because items stay open longer while monitoring and checks happen

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/definition-of-done).
