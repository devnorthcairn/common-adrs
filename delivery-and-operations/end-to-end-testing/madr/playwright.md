---
status: accepted
date: YYYY-MM-DD
---

# Write browser end-to-end tests with Playwright

## Context and Problem Statement

Which tool should we use for browser end-to-end tests?

Browser tests catch problems in the journeys users actually take. A shared tool lets teams share helpers, run tests in the same way and support each other.

## Considered Options

* Playwright
* Cypress
* Selenium
* Manual testing only

## Decision Outcome

Chosen option: "Playwright", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because tests run fast across Chromium, Firefox and WebKit with reliable waiting
* Bad, because teams need to learn its patterns to keep tests stable

## Pros and Cons of the Options

### Playwright

* Good, because tests run fast across Chromium, Firefox and WebKit with reliable waiting
* Bad, because teams need to learn its patterns to keep tests stable

### Cypress

* Good, because we get an excellent developer experience with time-travel debugging
* Bad, because multi-tab and some cross-origin scenarios are limited

### Selenium

* Good, because it supports the widest range of browsers and languages
* Bad, because tests are slower and need more effort to keep reliable

### Manual testing only

* Good, because there's no test code to maintain
* Bad, because regression testing is slow and gets skipped under pressure

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/end-to-end-testing).
