---
status: accepted
date: YYYY-MM-DD
---

# Encrypt stored data with keys held in our own hardware security module

## Context and Problem Statement

Who should manage the keys that encrypt stored data?

Almost all platforms encrypt data at rest, but who controls the keys decides who can ultimately read it. Some customers and regulators require organizations to hold their own keys.

## Considered Options

* The platform, automatically
* Us, in our key vault
* Us, in a dedicated hardware security module
* Depends on data sensitivity

## Decision Outcome

Chosen option: "Us, in a dedicated hardware security module", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because keys never leave hardware we control, meeting strict regulatory needs
* Bad, because it is expensive and specialized to run

## Pros and Cons of the Options

### The platform, automatically

* Good, because data is encrypted at rest with nothing for us to manage
* Bad, because we can't revoke the provider's access to the keys ourselves

### Us, in our key vault

* Good, because we control key rotation and can revoke access
* Bad, because losing or disabling a key makes data unreadable, so key management must be robust

### Us, in a dedicated hardware security module

* Good, because keys never leave hardware we control, meeting strict regulatory needs
* Bad, because it is expensive and specialized to run

### Depends on data sensitivity

* Good, because extra control is spent only where it matters
* Bad, because we need data classified to know which rule applies

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/encryption-keys).
