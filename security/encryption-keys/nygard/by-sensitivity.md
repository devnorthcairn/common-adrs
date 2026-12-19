# Choose encryption key management by data sensitivity

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should manage the keys that encrypt stored data?

Almost all platforms encrypt data at rest, but who controls the keys decides who can ultimately read it. Some customers and regulators require organizations to hold their own keys.

**Options considered:**

- The platform, automatically
- Us, in our key vault
- Us, in a dedicated hardware security module
- Depends on data sensitivity (chosen)

## Decision

We will choose encryption key management by data sensitivity.

_Add the reasons this answer fits your organization._

## Consequences

- Extra control is spent only where it matters.
- We need data classified to know which rule applies.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/encryption-keys).
