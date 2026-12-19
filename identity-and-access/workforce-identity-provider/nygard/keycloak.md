# Use Keycloak for staff sign-in

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** Which identity provider should staff sign in with?

A single identity provider for staff gives one place to grant, review and remove access. It is the basis for single sign-on, multi-factor authentication and leaver processes.

**Options considered:**

- Microsoft Entra ID
- Okta
- Google Workspace or Cloud Identity
- AWS IAM Identity Center
- Keycloak (chosen)

## Decision

We will use Keycloak for staff sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- We run an open-source identity provider under our own control.
- We own its hosting, upgrades, security and availability.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider).
