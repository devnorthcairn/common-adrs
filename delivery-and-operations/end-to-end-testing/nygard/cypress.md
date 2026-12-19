# Write browser end-to-end tests with Cypress

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which tool should we use for browser end-to-end tests?

Browser tests catch problems in the journeys users actually take. A shared tool lets teams share helpers, run tests in the same way and support each other.

**Options considered:**

- Playwright
- Cypress (chosen)
- Selenium
- Manual testing only

## Decision

We will write browser end-to-end tests with Cypress.

_Add the reasons this answer fits your organization._

## Consequences

- We get an excellent developer experience with time-travel debugging.
- Multi-tab and some cross-origin scenarios are limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/end-to-end-testing).
