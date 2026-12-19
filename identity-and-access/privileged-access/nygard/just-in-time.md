# Grant production admin access just in time, with approval

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should people get administrator access to production?

Administrator access to production is the most valuable target for attackers and the easiest way to cause outages by mistake. A clear rule balances safety with the ability to respond to incidents.

**Options considered:**

- Just-in-time elevation with approval (chosen)
- Separate admin accounts
- Changes only through pipelines
- Standing access for named engineers

## Decision

We will grant production admin access just in time, with approval.

_Add the reasons this answer fits your organization._

## Consequences

- Nobody holds standing admin rights, and every elevation is logged.
- Urgent fixes wait on approval unless break-glass access is planned.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/privileged-access).
