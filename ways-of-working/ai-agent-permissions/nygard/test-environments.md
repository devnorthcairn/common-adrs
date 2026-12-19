# Let AI agents act freely in test environments only

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** What should AI agents be allowed to do on their own?

AI agents can take actions such as changing code, data or settings. Deciding how much they can do unsupervised sets the balance between productivity and the risk of mistakes or misuse.

**Options considered:**

- Read and suggest only
- Act with approval for each action
- Act freely in test environments only (chosen)
- Act on their own within set limits

## Decision

We will let AI agents act freely in test environments only.

_Add the reasons this answer fits your organization._

## Consequences

- Agents can work quickly where mistakes are cheap.
- Promoting their work to production still needs people.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-agent-permissions).
