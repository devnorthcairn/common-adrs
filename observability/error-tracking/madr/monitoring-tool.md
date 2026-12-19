---
status: accepted
date: YYYY-MM-DD
---

# Capture application errors in our monitoring tool

## Context and Problem Statement

How should we capture and triage application errors?

Errors users hit should reach the team that can fix them, with enough detail to act. A shared approach makes errors visible and triage consistent across products.

## Considered Options

* Sentry
* Our monitoring tool's error tracking
* Error logs and alert rules

## Decision Outcome

Chosen option: "Our monitoring tool's error tracking", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because errors sit alongside logs, traces and metrics
* Bad, because grouping and triage workflows are less focused than dedicated tools

## Pros and Cons of the Options

### Sentry

* Good, because errors are grouped with stack traces, releases and affected users
* Bad, because it is another tool and bill alongside general monitoring

### Our monitoring tool's error tracking

* Good, because errors sit alongside logs, traces and metrics
* Bad, because grouping and triage workflows are less focused than dedicated tools

### Error logs and alert rules

* Good, because there's nothing new to buy
* Bad, because duplicate errors are hard to group and prioritize

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/error-tracking).
