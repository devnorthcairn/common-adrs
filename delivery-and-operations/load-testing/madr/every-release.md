---
status: accepted
date: YYYY-MM-DD
---

# Run automated load tests on every release

## Context and Problem Statement

How should we test performance under load?

Load testing shows how systems behave at expected and peak traffic before users find out. It needs realistic data and environments, so how often it runs is a trade-off between confidence and cost.

## Considered Options

* Automated load tests on every release
* Before major releases or peak periods
* Gradual rollouts watched in production
* Only when problems appear

## Decision Outcome

Chosen option: "Automated load tests on every release", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because performance regressions are caught before they ship
* Bad, because tests need a realistic environment and add time to the pipeline

## Pros and Cons of the Options

### Automated load tests on every release

* Good, because performance regressions are caught before they ship
* Bad, because tests need a realistic environment and add time to the pipeline

### Before major releases or peak periods

* Good, because effort goes where the risk is highest
* Bad, because gradual slowdowns between tests go unnoticed

### Gradual rollouts watched in production

* Good, because real traffic shows real behavior
* Bad, because some users can be affected before a problem is spotted

### Only when problems appear

* Good, because no time is spent on load testing up front
* Bad, because users find performance problems first

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/load-testing).
