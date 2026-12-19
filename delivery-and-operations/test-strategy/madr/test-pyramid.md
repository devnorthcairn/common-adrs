---
status: accepted
date: YYYY-MM-DD
---

# Balance automated tests as a pyramid, mostly unit tests

## Context and Problem Statement

How should we balance our automated tests?

The mix of automated tests decides how quickly feedback arrives and how much confidence each release has. A shared strategy keeps pipelines fast and tests worth maintaining.

## Considered Options

* Mostly unit tests, fewer end-to-end tests
* Mostly integration tests
* Mostly end-to-end tests
* Based on the risk of each area

## Decision Outcome

Chosen option: "Mostly unit tests, fewer end-to-end tests", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because tests are fast and pinpoint failures
* Bad, because unit tests can miss problems where components meet

## Pros and Cons of the Options

### Mostly unit tests, fewer end-to-end tests

* Good, because tests are fast and pinpoint failures
* Bad, because unit tests can miss problems where components meet

### Mostly integration tests

* Good, because tests reflect real behavior with fewer mocks
* Bad, because they run slower and need realistic test environments

### Mostly end-to-end tests

* Good, because tests check what users actually do
* Bad, because suites are slow and brittle, and failures are hard to diagnose

### Based on the risk of each area

* Good, because effort goes where failures would hurt most
* Bad, because teams need shared judgment about what is risky

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-strategy).
