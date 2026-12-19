# Encrypt stored data with platform-managed keys

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Who should manage the keys that encrypt stored data?

Almost all platforms encrypt data at rest, but who controls the keys decides who can ultimately read it. Some customers and regulators require organizations to hold their own keys.

**Options considered:**

- The platform, automatically (chosen)
- Us, in our key vault
- Us, in a dedicated hardware security module
- Depends on data sensitivity

## Decision

We will encrypt stored data with platform-managed keys.

_Add the reasons this answer fits your organization._

## Consequences

- Data is encrypted at rest with nothing for us to manage.
- We can't revoke the provider's access to the keys ourselves.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/encryption-keys).
