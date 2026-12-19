# Allow AI coding assistants only for non-sensitive code

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should engineers use AI coding assistants?

AI coding assistants can speed up development but send code to external services and can suggest insecure or licensed code. A clear policy sets which tools are allowed and how their output is reviewed.

**Options considered:**

- An approved assistant for everyone
- Any assistant on an approved list
- Only for non-sensitive code (chosen)
- Not allowed

## Decision

We will allow AI coding assistants only for non-sensitive code.

_Add the reasons this answer fits your organization._

## Consequences

- Sensitive code stays away from AI services.
- Engineers must judge what counts as sensitive.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-coding-assistants).
