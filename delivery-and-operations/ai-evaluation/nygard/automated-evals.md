# Check AI features against automated evaluation sets in CI

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check the quality of our AI features?

AI features can change behavior when prompts, models or data change, and normal tests don't catch it. A shared approach to evaluation makes quality visible before and after release.

**Options considered:**

- Automated evaluation sets in CI (chosen)
- People review sampled outputs
- Monitoring and user feedback in production
- Manual testing before release

## Decision

We will check AI features against automated evaluation sets in CI.

_Add the reasons this answer fits your organization._

## Consequences

- Changes to prompts or models are measured before release.
- Building and maintaining good evaluation sets takes real effort.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-evaluation).
