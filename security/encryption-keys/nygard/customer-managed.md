# Encrypt stored data with customer-managed keys

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should manage the keys that encrypt stored data?

Almost all platforms encrypt data at rest, but who controls the keys decides who can ultimately read it. Some customers and regulators require organizations to hold their own keys.

**Options considered:**

- The platform, automatically
- Us, in our key vault (chosen)
- Us, in a dedicated hardware security module
- Depends on data sensitivity

## Decision

We will encrypt stored data with customer-managed keys.

_Add the reasons this answer fits your organization._

## Consequences

- We control key rotation and can revoke access.
- Losing or disabling a key makes data unreadable, so key management must be robust.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/encryption-keys).
