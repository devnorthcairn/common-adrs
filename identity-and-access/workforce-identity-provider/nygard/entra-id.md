# Use Microsoft Entra ID for staff sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which identity provider should staff sign in with?

A single identity provider for staff gives one place to grant, review and remove access. It is the basis for single sign-on, multi-factor authentication and leaver processes.

**Options considered:**

- Microsoft Entra ID (chosen)
- Okta
- Google Workspace or Cloud Identity
- AWS IAM Identity Center
- Keycloak

## Decision

We will use Microsoft Entra ID for staff sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- Staff use one account across Microsoft 365, Azure and connected apps.
- Conditional access and licensing features depend on the Entra plan.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider).
