# Report API errors in our own standard format

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our APIs report errors?

Consistent error responses make APIs easier to use and support, and stop internal details leaking to clients. Agreeing the format early avoids breaking clients to change it later.

**Options considered:**

- Problem Details (RFC 9457)
- Our own error format (chosen)
- Each framework's default

## Decision

We will report API errors in our own standard format.

_Add the reasons this answer fits your organization._

## Consequences

- The format fits exactly what our clients need.
- Every client and team has to learn a format nobody else uses.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-error-format).
