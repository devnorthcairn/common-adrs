# Authenticate API clients with OAuth 2.0 access tokens

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should clients authenticate to our APIs?

API authentication decides who can call an API and how easily credentials can be leaked or revoked. Using one approach across APIs simplifies clients, gateways and audits.

**Options considered:**

- OAuth 2.0 access tokens (chosen)
- API keys
- Client certificates (mutual TLS)
- Network restrictions only

## Decision

We will authenticate API clients with OAuth 2.0 access tokens.

_Add the reasons this answer fits your organization._

## Consequences

- Access is scoped, short-lived and tied to an identity provider.
- Clients need to handle token requests and refresh.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-authentication).
