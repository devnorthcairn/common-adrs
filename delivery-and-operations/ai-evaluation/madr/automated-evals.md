---
status: accepted
date: YYYY-MM-DD
---

# Check AI features against automated evaluation sets in CI

## Context and Problem Statement

How should we check the quality of our AI features?

AI features can change behavior when prompts, models or data change, and normal tests don't catch it. A shared approach to evaluation makes quality visible before and after release.

## Considered Options

* Automated evaluation sets in CI
* People review sampled outputs
* Monitoring and user feedback in production
* Manual testing before release

## Decision Outcome

Chosen option: "Automated evaluation sets in CI", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because changes to prompts or models are measured before release
* Bad, because building and maintaining good evaluation sets takes real effort

## Pros and Cons of the Options

### Automated evaluation sets in CI

* Good, because changes to prompts or models are measured before release
* Bad, because building and maintaining good evaluation sets takes real effort

### People review sampled outputs

* Good, because reviewers catch problems that metrics miss
* Bad, because it is slow and doesn't scale to every change

### Monitoring and user feedback in production

* Good, because we learn how features perform with real use
* Bad, because problems are found after users meet them

### Manual testing before release

* Good, because it needs no special tooling
* Bad, because results vary between testers, and regressions are easy to miss

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-evaluation).
