---
status: accepted
date: YYYY-MM-DD
---

# Inject controlled faults in production

## Context and Problem Statement

How should we test that systems survive failures?

Systems fail in ways that normal testing doesn't show. Deliberately testing failure builds confidence in recovery plans, but the approach must match how mature the team's monitoring and safeguards are.

## Considered Options

* Planned game days
* Automated fault injection in test
* Controlled fault injection in production
* Disaster recovery exercises only

## Decision Outcome

Chosen option: "Controlled fault injection in production", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we learn how the real system behaves under failure
* Bad, because it needs mature monitoring and safeguards to limit the impact on users

## Pros and Cons of the Options

### Planned game days

* Good, because teams practice responding and find gaps in runbooks
* Bad, because each game day takes preparation and people's time

### Automated fault injection in test

* Good, because weaknesses are found continuously without risk to users
* Bad, because test environments may not fail the way production does

### Controlled fault injection in production

* Good, because we learn how the real system behaves under failure
* Bad, because it needs mature monitoring and safeguards to limit the impact on users

### Disaster recovery exercises only

* Good, because recovery from the biggest failures is proven
* Bad, because smaller, more common failures are not tested

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resilience-testing).
