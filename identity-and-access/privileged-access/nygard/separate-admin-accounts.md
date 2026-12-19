# Use separate admin accounts for production access

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should people get administrator access to production?

Administrator access to production is the most valuable target for attackers and the easiest way to cause outages by mistake. A clear rule balances safety with the ability to respond to incidents.

**Options considered:**

- Just-in-time elevation with approval
- Separate admin accounts (chosen)
- Changes only through pipelines
- Standing access for named engineers

## Decision

We will use separate admin accounts for production access.

_Add the reasons this answer fits your organization._

## Consequences

- Everyday accounts can't change production, limiting damage from phishing.
- Admin accounts still hold standing rights.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/privileged-access).
