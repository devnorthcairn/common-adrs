# Report API errors in each framework's default format

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our APIs report errors?

Consistent error responses make APIs easier to use and support, and stop internal details leaking to clients. Agreeing the format early avoids breaking clients to change it later.

**Options considered:**

- Problem Details (RFC 9457)
- Our own error format
- Each framework's default (chosen)

## Decision

We will report API errors in each framework's default format.

_Add the reasons this answer fits your organization._

## Consequences

- There is nothing to build or agree.
- Errors look different from one API to the next.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-error-format).
