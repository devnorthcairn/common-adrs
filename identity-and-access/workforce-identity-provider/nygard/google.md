# Use Google identity for staff sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which identity provider should staff sign in with?

A single identity provider for staff gives one place to grant, review and remove access. It is the basis for single sign-on, multi-factor authentication and leaver processes.

**Options considered:**

- Microsoft Entra ID
- Okta
- Google Workspace or Cloud Identity (chosen)
- AWS IAM Identity Center
- Keycloak

## Decision

We will use Google identity for staff sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- Staff use one account across Google Workspace and connected apps.
- Some enterprise and on-premises integrations need extra tooling.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider).
