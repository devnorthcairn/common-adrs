# Allow text message or phone codes for staff sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should staff prove who they are when signing in?

Stolen passwords are behind most account compromises. Agreeing how staff prove their identity sets the baseline every system and supplier must support.

**Options considered:**

- Phishing-resistant methods
- Authenticator app with number matching
- Text message or phone call codes (chosen)
- Extra checks only when risk is high

## Decision

We will allow text message or phone codes for staff sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- It works for almost everyone with little training.
- Codes can be intercepted or redirected, so protection is weaker.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-factor-authentication).
