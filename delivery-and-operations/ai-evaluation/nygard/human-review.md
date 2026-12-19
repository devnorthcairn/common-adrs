# Check AI features by having people review sampled outputs

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check the quality of our AI features?

AI features can change behavior when prompts, models or data change, and normal tests don't catch it. A shared approach to evaluation makes quality visible before and after release.

**Options considered:**

- Automated evaluation sets in CI
- People review sampled outputs (chosen)
- Monitoring and user feedback in production
- Manual testing before release

## Decision

We will check AI features by having people review sampled outputs.

_Add the reasons this answer fits your organization._

## Consequences

- Reviewers catch problems that metrics miss.
- It is slow and doesn't scale to every change.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-evaluation).
