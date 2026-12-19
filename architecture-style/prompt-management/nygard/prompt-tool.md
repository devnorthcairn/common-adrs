# Keep prompts in a prompt management tool

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep the prompts our applications use?

Prompts shape how AI features behave, so changing one is like changing code. Where they live decides how changes are reviewed, tested and rolled back.

**Options considered:**

- In code, versioned with the app
- In a prompt management tool (chosen)
- In configuration

## Decision

We will keep prompts in a prompt management tool.

_Add the reasons this answer fits your organization._

## Consequences

- Prompts can be tested, compared and changed without a release.
- It adds a tool, and changes can bypass normal review.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/prompt-management).
