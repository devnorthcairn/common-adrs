# Use AWS IAM Identity Center for staff sign-in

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
- AWS IAM Identity Center (chosen)
- Keycloak

## Decision

We will use AWS IAM Identity Center for staff sign-in.

_Add the reasons this answer fits your organization._

## Consequences

- Access to AWS accounts is managed in one place.
- It usually still needs a separate directory for non-AWS apps.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider).
