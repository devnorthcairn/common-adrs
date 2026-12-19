# Check AI features through production monitoring and user feedback

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check the quality of our AI features?

AI features can change behavior when prompts, models or data change, and normal tests don't catch it. A shared approach to evaluation makes quality visible before and after release.

**Options considered:**

- Automated evaluation sets in CI
- People review sampled outputs
- Monitoring and user feedback in production (chosen)
- Manual testing before release

## Decision

We will check AI features through production monitoring and user feedback.

_Add the reasons this answer fits your organization._

## Consequences

- We learn how features perform with real use.
- Problems are found after users meet them.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-evaluation).
