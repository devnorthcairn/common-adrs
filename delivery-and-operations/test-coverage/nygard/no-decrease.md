# Block changes that reduce test coverage

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What test coverage should code changes meet?

Coverage shows which code tests exercise, but not whether the tests are good. A shared rule sets expectations in code review and stops coverage quietly eroding.

**Options considered:**

- A minimum percentage enforced in CI
- Coverage must not drop (chosen)
- Reported but not enforced
- Not measured

## Decision

We will block changes that reduce test coverage.

_Add the reasons this answer fits your organization._

## Consequences

- Coverage only improves, without an arbitrary target.
- Legitimate refactoring can be blocked by small drops.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/test-coverage).
