---
status: accepted
date: YYYY-MM-DD
---

# Enforce code style with formatters and linters in CI

## Context and Problem Statement

How should we keep code style consistent?

Consistent code is easier to read, review and change. Automating style removes a common source of review noise.

## Considered Options

* Automatic formatters and linters enforced in CI
* Shared editor settings
* A written style guide

## Decision Outcome

Chosen option: "Automatic formatters and linters enforced in CI", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because style is rarely debated in reviews
* Bad, because introducing it to existing code creates one large formatting change

## Pros and Cons of the Options

### Automatic formatters and linters enforced in CI

* Good, because style is rarely debated in reviews
* Bad, because introducing it to existing code creates one large formatting change

### Shared editor settings

* Good, because it is light-touch and easy to adopt
* Bad, because nothing stops inconsistent code being merged

### A written style guide

* Good, because conventions beyond formatting can be explained
* Bad, because it relies on reviewers remembering and applying it

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/code-style).
