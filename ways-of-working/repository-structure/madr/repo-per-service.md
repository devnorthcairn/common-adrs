---
status: accepted
date: YYYY-MM-DD
---

# Keep each service or app in its own repository

## Context and Problem Statement

How should code be split across repositories?

Repository structure affects how code is shared, how builds run and how ownership works. Changing it later is disruptive, so it is worth agreeing early.

## Considered Options

* One repository for everything
* One repository per service or app
* One repository per team

## Decision Outcome

Chosen option: "One repository per service or app", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because ownership, permissions and pipelines are clear and independent
* Bad, because changes across services need coordinated pull requests

## Pros and Cons of the Options

### One repository for everything

* Good, because cross-cutting changes are atomic and code sharing is easy
* Bad, because builds and permissions need tooling to scale

### One repository per service or app

* Good, because ownership, permissions and pipelines are clear and independent
* Bad, because changes across services need coordinated pull requests

### One repository per team

* Good, because teams control their own code and workflows
* Bad, because shared code between teams needs packaging

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/repository-structure).
