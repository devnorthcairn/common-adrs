# Test web applications end to end manually

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tool should we use for browser end-to-end tests?

Browser tests catch problems in the journeys users actually take. A shared tool lets teams share helpers, run tests in the same way and support each other.

**Options considered:**

- Playwright
- Cypress
- Selenium
- Manual testing only (chosen)

## Decision

We will test web applications end to end manually.

_Add the reasons this answer fits your organization._

## Consequences

- There's no test code to maintain.
- Regression testing is slow and gets skipped under pressure.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/end-to-end-testing).
