# Encrypt stored data with keys held in our own hardware security module

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should manage the keys that encrypt stored data?

Almost all platforms encrypt data at rest, but who controls the keys decides who can ultimately read it. Some customers and regulators require organizations to hold their own keys.

**Options considered:**

- The platform, automatically
- Us, in our key vault
- Us, in a dedicated hardware security module (chosen)
- Depends on data sensitivity

## Decision

We will encrypt stored data with keys held in our own hardware security module.

_Add the reasons this answer fits your organization._

## Consequences

- Keys never leave hardware we control, meeting strict regulatory needs.
- It is expensive and specialized to run.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/encryption-keys).
