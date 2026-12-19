---
status: accepted
date: YYYY-MM-DD
---

# Authenticate API clients with OAuth 2.0 access tokens

## Context and Problem Statement

How should clients authenticate to our APIs?

API authentication decides who can call an API and how easily credentials can be leaked or revoked. Using one approach across APIs simplifies clients, gateways and audits.

## Considered Options

* OAuth 2.0 access tokens
* API keys
* Client certificates (mutual TLS)
* Network restrictions only

## Decision Outcome

Chosen option: "OAuth 2.0 access tokens", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because access is scoped, short-lived and tied to an identity provider
* Bad, because clients need to handle token requests and refresh

## Pros and Cons of the Options

### OAuth 2.0 access tokens

* Good, because access is scoped, short-lived and tied to an identity provider
* Bad, because clients need to handle token requests and refresh

### API keys

* Good, because keys are simple for clients to use
* Bad, because keys are long-lived and easy to leak, so they need rotation and limits

### Client certificates (mutual TLS)

* Good, because authentication is strong and happens at the connection
* Bad, because issuing and renewing certificates for every client is work

### Network restrictions only

* Good, because there are no credentials for clients to manage
* Bad, because anyone on the allowed network can call the API

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/api-authentication).
