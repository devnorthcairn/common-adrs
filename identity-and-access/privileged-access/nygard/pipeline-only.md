# Allow production changes only through automated pipelines

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should people get administrator access to production?

Administrator access to production is the most valuable target for attackers and the easiest way to cause outages by mistake. A clear rule balances safety with the ability to respond to incidents.

**Options considered:**

- Just-in-time elevation with approval
- Separate admin accounts
- Changes only through pipelines (chosen)
- Standing access for named engineers

## Decision

We will allow production changes only through automated pipelines.

_Add the reasons this answer fits your organization._

## Consequences

- Every change is reviewed, repeatable and recorded.
- Investigating live incidents needs a separate, controlled route.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/privileged-access).
