# Use Okta for staff sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which identity provider should staff sign in with?

A single identity provider for staff gives one place to grant, review and remove access. It is the basis for single sign-on, multi-factor authentication and leaver processes.

**Options considered:**

- Microsoft Entra ID
- Okta (chosen)
- Google Workspace or Cloud Identity
- AWS IAM Identity Center
- Keycloak

## Decision

We will use Okta for staff sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- We get a vendor-neutral identity layer with a large catalogue of app integrations.
- It is another subscription to run alongside directory services we may already have.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider).
