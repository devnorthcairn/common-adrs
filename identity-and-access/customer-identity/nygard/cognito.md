# Use Amazon Cognito for customer sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should customers and external users sign in?

Customer sign-in affects security, user experience and how personal data is held. Using one approach across products avoids repeated security work and gives customers a consistent experience.

**Options considered:**

- Microsoft Entra External ID
- Auth0
- Amazon Cognito (chosen)
- Firebase Authentication
- Keycloak
- Built into the application

## Decision

We will use Amazon Cognito for customer sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- We get low-cost customer identity that integrates with AWS services.
- Customising sign-in journeys takes more effort than with dedicated identity products.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
