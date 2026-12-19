# Authenticate API clients with API keys

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should clients authenticate to our APIs?

API authentication decides who can call an API and how easily credentials can be leaked or revoked. Using one approach across APIs simplifies clients, gateways and audits.

**Options considered:**

- OAuth 2.0 access tokens
- API keys (chosen)
- Client certificates (mutual TLS)
- Network restrictions only

## Decision

We will authenticate API clients with API keys.

_Add the reasons this answer fits your organization._

## Consequences

- Keys are simple for clients to use.
- Keys are long-lived and easy to leak, so they need rotation and limits.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-authentication).
