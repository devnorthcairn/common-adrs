# Use Keycloak for customer sign-in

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
- Keycloak (chosen)
- Built into the application

## Decision

We will use Keycloak for customer sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- We keep full control over customer identity data and flows.
- We own hosting, scaling, security patches and availability.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
