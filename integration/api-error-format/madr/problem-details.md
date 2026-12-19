---
status: accepted
date: YYYY-MM-DD
---

# Report API errors as Problem Details (RFC 9457)

## Context and Problem Statement

How should our APIs report errors?

Consistent error responses make APIs easier to use and support, and stop internal details leaking to clients. Agreeing the format early avoids breaking clients to change it later.

## Considered Options

* Problem Details (RFC 9457)
* Our own error format
* Each framework's default

## Decision Outcome

Chosen option: "Problem Details (RFC 9457)", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because clients get a standard, machine-readable error format
* Bad, because teams still need to agree error types and how much detail to show

## Pros and Cons of the Options

### Problem Details (RFC 9457)

* Good, because clients get a standard, machine-readable error format
* Bad, because teams still need to agree error types and how much detail to show

### Our own error format

* Good, because the format fits exactly what our clients need
* Bad, because every client and team has to learn a format nobody else uses

### Each framework's default

* Good, because there is nothing to build or agree
* Bad, because errors look different from one API to the next

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-error-format).
