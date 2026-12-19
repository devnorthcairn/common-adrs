---
status: accepted
date: YYYY-MM-DD
---

# Enforce a minimum test coverage percentage in CI

## Context and Problem Statement

What test coverage should code changes meet?

Coverage shows which code tests exercise, but not whether the tests are good. A shared rule sets expectations in code review and stops coverage quietly eroding.

## Considered Options

* A minimum percentage enforced in CI
* Coverage must not drop
* Reported but not enforced
* Not measured

## Decision Outcome

Chosen option: "A minimum percentage enforced in CI", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because untested code can't slip in unnoticed
* Bad, because teams may write tests to hit the number rather than to catch bugs

## Pros and Cons of the Options

### A minimum percentage enforced in CI

* Good, because untested code can't slip in unnoticed
* Bad, because teams may write tests to hit the number rather than to catch bugs

### Coverage must not drop

* Good, because coverage only improves, without an arbitrary target
* Bad, because legitimate refactoring can be blocked by small drops

### Reported but not enforced

* Good, because teams see coverage and use judgment
* Bad, because coverage drifts down when delivery pressure rises

### Not measured

* Good, because there is no tooling or debate about numbers
* Bad, because gaps in testing are invisible

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-coverage).
