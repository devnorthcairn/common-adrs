# Enforce a minimum test coverage percentage in CI

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What test coverage should code changes meet?

Coverage shows which code tests exercise, but not whether the tests are good. A shared rule sets expectations in code review and stops coverage quietly eroding.

**Options considered:**

- A minimum percentage enforced in CI (chosen)
- Coverage must not drop
- Reported but not enforced
- Not measured

## Decision

We will enforce a minimum test coverage percentage in CI.

_Add the reasons this answer fits your organization._

## Consequences

- Untested code can't slip in unnoticed.
- Teams may write tests to hit the number rather than to catch bugs.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-coverage).
