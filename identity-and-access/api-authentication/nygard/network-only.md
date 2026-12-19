# Restrict API access by network location only

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should clients authenticate to our APIs?

API authentication decides who can call an API and how easily credentials can be leaked or revoked. Using one approach across APIs simplifies clients, gateways and audits.

**Options considered:**

- OAuth 2.0 access tokens
- API keys
- Client certificates (mutual TLS)
- Network restrictions only (chosen)

## Decision

We will restrict API access by network location only.

_Add the reasons this answer fits your organization._

## Consequences

- There are no credentials for clients to manage.
- Anyone on the allowed network can call the API.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-authentication).
