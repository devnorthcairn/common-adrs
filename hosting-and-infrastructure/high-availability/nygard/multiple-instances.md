# Run several instances of critical services in one location

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should critical services stay up if a server or zone fails?

High availability decides which failures users notice. Spreading across zones protects against more failures but costs more and can complicate stateful services.

**Options considered:**

- Spread across availability zones
- Several instances in one location (chosen)
- One instance, restored when it fails

## Decision

We will run several instances of critical services in one location.

_Add the reasons this answer fits your organization._

## Consequences

- A single server failure is survived cheaply.
- A zone or site failure still takes the service down.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/high-availability).
