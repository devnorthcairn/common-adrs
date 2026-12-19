---
status: accepted
date: YYYY-MM-DD
---

# Update dependencies through automated pull requests merged promptly

## Context and Problem Statement

How should we keep dependencies up to date?

Out-of-date dependencies are a common source of security vulnerabilities and painful upgrades. A shared approach decides how much routine effort goes into staying current.

## Considered Options

* Automated pull requests, merged promptly
* Automated pull requests, batched on a schedule
* Planned upgrade work
* Only when we need a fix or feature

## Decision Outcome

Chosen option: "Automated pull requests, merged promptly", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because updates are small and security fixes arrive quickly
* Bad, because the steady stream of pull requests needs good tests and attention

## Pros and Cons of the Options

### Automated pull requests, merged promptly

* Good, because updates are small and security fixes arrive quickly
* Bad, because the steady stream of pull requests needs good tests and attention

### Automated pull requests, batched on a schedule

* Good, because update work is predictable and less disruptive
* Bad, because fixes wait for the next batch unless urgent ones skip the queue

### Planned upgrade work

* Good, because upgrades get focused time and testing
* Bad, because dependencies fall far behind between upgrades, so each one is bigger and riskier

### Only when we need a fix or feature

* Good, because there is no routine update work
* Bad, because known vulnerabilities linger, and eventual upgrades are painful

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/dependency-updates).
