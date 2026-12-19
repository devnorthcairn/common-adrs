# Report API errors as Problem Details (RFC 9457)

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our APIs report errors?

Consistent error responses make APIs easier to use and support, and stop internal details leaking to clients. Agreeing the format early avoids breaking clients to change it later.

**Options considered:**

- Problem Details (RFC 9457) (chosen)
- Our own error format
- Each framework's default

## Decision

We will report API errors as Problem Details (RFC 9457).

_Add the reasons this answer fits your organization._

## Consequences

- Clients get a standard, machine-readable error format.
- Teams still need to agree error types and how much detail to show.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-error-format).
