# Rely on automated security scanning instead of penetration tests

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How often should our systems be penetration tested?

Penetration tests find weaknesses that automated tools miss, and customers often ask for evidence of them. Agreeing the frequency sets the budget and the assurance offered.

**Options considered:**

- Annually and after major changes
- Continuously, with a bug bounty or testing service
- Before launching new systems only
- Automated scanning only (chosen)

## Decision

We will rely on automated security scanning instead of penetration tests.

_Add the reasons this answer fits your organization._

## Consequences

- It is cheap and frequent.
- Logic flaws and chained attacks are missed.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/penetration-testing).
