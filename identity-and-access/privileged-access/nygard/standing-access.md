# Give named engineers standing production access

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should people get administrator access to production?

Administrator access to production is the most valuable target for attackers and the easiest way to cause outages by mistake. A clear rule balances safety with the ability to respond to incidents.

**Options considered:**

- Just-in-time elevation with approval
- Separate admin accounts
- Changes only through pipelines
- Standing access for named engineers (chosen)

## Decision

We will give named engineers standing production access.

_Add the reasons this answer fits your organization._

## Consequences

- Incidents can be handled immediately.
- A compromised account has full access, and audits are harder.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/privileged-access).
