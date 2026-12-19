---
status: accepted
date: YYYY-MM-DD
---

# Apply security patches automatically as they are released

## Context and Problem Statement

How quickly should we apply security patches?

Unpatched software is one of the most common ways attackers get in. A clear patching rule sets expectations for every team and supplier, and many standards require one.

## Considered Options

* Within set days by severity
* Automatically as soon as available
* In a monthly maintenance cycle

## Decision Outcome

Chosen option: "Automatically as soon as available", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because exposure windows are as short as possible
* Bad, because an occasional faulty patch can break systems without warning

## Pros and Cons of the Options

### Within set days by severity

* Good, because critical issues are fixed fast and minor ones are batched
* Bad, because we need tracking to prove deadlines are met

### Automatically as soon as available

* Good, because exposure windows are as short as possible
* Bad, because an occasional faulty patch can break systems without warning

### In a monthly maintenance cycle

* Good, because patching is predictable and tested
* Bad, because critical vulnerabilities can stay open for weeks unless handled separately

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/patching-policy).
