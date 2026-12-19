# Authenticate API clients with client certificates

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should clients authenticate to our APIs?

API authentication decides who can call an API and how easily credentials can be leaked or revoked. Using one approach across APIs simplifies clients, gateways and audits.

**Options considered:**

- OAuth 2.0 access tokens
- API keys
- Client certificates (mutual TLS) (chosen)
- Network restrictions only

## Decision

We will authenticate API clients with client certificates.

_Add the reasons this answer fits your organization._

## Consequences

- Authentication is strong and happens at the connection.
- Issuing and renewing certificates for every client is work.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-authentication).
