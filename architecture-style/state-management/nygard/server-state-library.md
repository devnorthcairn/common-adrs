# Cache server data with a server-state library and keep the rest local

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should web front ends manage application state?

How a front end manages state affects how easy it is to reason about, test and change as it grows. A shared approach stops each screen or team solving it differently.

**Options considered:**

- The framework's built-in state and context
- A central store library
- A server-state library plus local state (chosen)

## Decision

We will cache server data with a server-state library and keep the rest local.

_Add the reasons this answer fits your organization._

## Consequences

- Fetching, caching and refreshing server data is handled consistently.
- Teams need to be clear about which state belongs to the server and which to the screen.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/state-management).
