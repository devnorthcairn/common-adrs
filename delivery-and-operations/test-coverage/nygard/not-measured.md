# Leave test coverage unmeasured

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What test coverage should code changes meet?

Coverage shows which code tests exercise, but not whether the tests are good. A shared rule sets expectations in code review and stops coverage quietly eroding.

**Options considered:**

- A minimum percentage enforced in CI
- Coverage must not drop
- Reported but not enforced
- Not measured (chosen)

## Decision

We will leave test coverage unmeasured.

_Add the reasons this answer fits your organization._

## Consequences

- There is no tooling or debate about numbers.
- Gaps in testing are invisible.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-coverage).
