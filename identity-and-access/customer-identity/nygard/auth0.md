# Use Auth0 for customer sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should customers and external users sign in?

Customer sign-in affects security, user experience and how personal data is held. Using one approach across products avoids repeated security work and gives customers a consistent experience.

**Options considered:**

- Microsoft Entra External ID
- Auth0 (chosen)
- Amazon Cognito
- Firebase Authentication
- Keycloak
- Built into the application

## Decision

We will use Auth0 for customer sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- We get flexible sign-in flows and social logins with little code.
- Costs grow with active users and premium features.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
