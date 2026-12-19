# Report test coverage without enforcing it

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What test coverage should code changes meet?

Coverage shows which code tests exercise, but not whether the tests are good. A shared rule sets expectations in code review and stops coverage quietly eroding.

**Options considered:**

- A minimum percentage enforced in CI
- Coverage must not drop
- Reported but not enforced (chosen)
- Not measured

## Decision

We will report test coverage without enforcing it.

_Add the reasons this answer fits your organization._

## Consequences

- Teams see coverage and use judgment.
- Coverage drifts down when delivery pressure rises.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-coverage).
