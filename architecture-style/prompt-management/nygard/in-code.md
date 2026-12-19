# Keep prompts in code, versioned and released with the application

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Where should we keep the prompts our applications use?

Prompts shape how AI features behave, so changing one is like changing code. Where they live decides how changes are reviewed, tested and rolled back.

**Options considered:**

- In code, versioned with the app (chosen)
- In a prompt management tool
- In configuration

## Decision

We will keep prompts in code, versioned and released with the application.

_Add the reasons this answer fits your organization._

## Consequences

- Prompt changes are reviewed and tested like any code.
- Changing a prompt needs a release.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/prompt-management).
