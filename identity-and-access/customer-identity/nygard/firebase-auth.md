# Use Firebase Authentication for customer sign-in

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
- Firebase Authentication (chosen)
- Keycloak
- Built into the application

## Decision

We will use Firebase Authentication for customer sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- Sign-in for web and mobile apps is quick to set up.
- Enterprise features such as fine-grained administration are limited.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
