# Check AI features with manual testing before release

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we check the quality of our AI features?

AI features can change behavior when prompts, models or data change, and normal tests don't catch it. A shared approach to evaluation makes quality visible before and after release.

**Options considered:**

- Automated evaluation sets in CI
- People review sampled outputs
- Monitoring and user feedback in production
- Manual testing before release (chosen)

## Decision

We will check AI features with manual testing before release.

_Add the reasons this answer fits your organization._

## Consequences

- It needs no special tooling.
- Results vary between testers, and regressions are easy to miss.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-evaluation).
