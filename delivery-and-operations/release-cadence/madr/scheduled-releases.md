---
status: accepted
date: YYYY-MM-DD
---

# Release to production on a fixed schedule a few times a year

## Context and Problem Statement

How often should we release to production?

Release frequency affects risk, feedback speed and how much process each release needs. Agreeing it sets expectations for teams, customers and support.

## Considered Options

* On every merge
* Daily or weekly
* At the end of each sprint
* Scheduled releases a few times a year

## Decision Outcome

Chosen option: "Scheduled releases a few times a year", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because releases suit customers who need advance notice and testing
* Bad, because fixes and features wait months, and each release is large

## Pros and Cons of the Options

### On every merge

* Good, because changes reach users within minutes, in small, low-risk batches
* Bad, because it needs strong automated tests and monitoring

### Daily or weekly

* Good, because releases are frequent and predictable
* Bad, because some changes wait for the next release

### At the end of each sprint

* Good, because releases line up with planning and demos
* Bad, because larger batches make each release riskier

### Scheduled releases a few times a year

* Good, because releases suit customers who need advance notice and testing
* Bad, because fixes and features wait months, and each release is large

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/release-cadence).
