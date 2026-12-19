# Build customer sign-in into the application

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should customers and external users sign in?

Customer sign-in affects security, user experience and how personal data is held. Using one approach across products avoids repeated security work and gives customers a consistent experience.

**Options considered:**

- Microsoft Entra External ID
- Auth0
- Amazon Cognito
- Firebase Authentication
- Keycloak
- Built into the application (chosen)

## Decision

We will build customer sign-in into the application.

_Add the reasons this answer fits your organization._

## Consequences

- We have complete control over the experience.
- We take on password storage, account recovery and security risk ourselves.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
