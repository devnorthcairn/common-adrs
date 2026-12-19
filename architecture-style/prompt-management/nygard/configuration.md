# Keep prompts in application configuration

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep the prompts our applications use?

Prompts shape how AI features behave, so changing one is like changing code. Where they live decides how changes are reviewed, tested and rolled back.

**Options considered:**

- In code, versioned with the app
- In a prompt management tool
- In configuration (chosen)

## Decision

We will keep prompts in application configuration.

_Add the reasons this answer fits your organization._

## Consequences

- Prompts can change without a release using existing tooling.
- Configuration changes need their own review and rollback.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/prompt-management).
