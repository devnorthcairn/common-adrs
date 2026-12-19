# Keep cloud resource names simple and describe resources with tags

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we name cloud resources?

Consistent names make resources easy to find, secure and cost. Many resource names can't be changed after creation, so the convention needs agreeing early.

**Options considered:**

- Our own pattern with environment and purpose
- The provider's recommended convention
- Rely on tags, keep names simple (chosen)
- Each team chooses

## Decision

We will keep cloud resource names simple and describe resources with tags.

_Add the reasons this answer fits your organization._

## Consequences

- Names stay short, and tags can change without recreating resources.
- Tags must be enforced, or resources become hard to identify.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/resource-naming).
