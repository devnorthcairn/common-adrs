# Use Microsoft Entra External ID for customer sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should customers and external users sign in?

Customer sign-in affects security, user experience and how personal data is held. Using one approach across products avoids repeated security work and gives customers a consistent experience.

**Options considered:**

- Microsoft Entra External ID (chosen)
- Auth0
- Amazon Cognito
- Firebase Authentication
- Keycloak
- Built into the application

## Decision

We will use Microsoft Entra External ID for customer sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- Customer identity sits alongside our Microsoft tenant and tooling.
- Branding and user journeys follow what the service supports.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
