---
status: accepted
date: YYYY-MM-DD
---

# Use Google identity for staff sign-in

## Context and Problem Statement

Which identity provider should staff sign in with?

A single identity provider for staff gives one place to grant, review and remove access. It is the basis for single sign-on, multi-factor authentication and leaver processes.

## Considered Options

* Microsoft Entra ID
* Okta
* Google Workspace or Cloud Identity
* AWS IAM Identity Center
* Keycloak

## Decision Outcome

Chosen option: "Google Workspace or Cloud Identity", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because staff use one account across Google Workspace and connected apps
* Bad, because some enterprise and on-premises integrations need extra tooling

## Pros and Cons of the Options

### Microsoft Entra ID

* Good, because staff use one account across Microsoft 365, Azure and connected apps
* Bad, because conditional access and licensing features depend on the Entra plan

### Okta

* Good, because we get a vendor-neutral identity layer with a large catalogue of app integrations
* Bad, because it is another subscription to run alongside directory services we may already have

### Google Workspace or Cloud Identity

* Good, because staff use one account across Google Workspace and connected apps
* Bad, because some enterprise and on-premises integrations need extra tooling

### AWS IAM Identity Center

* Good, because access to AWS accounts is managed in one place
* Bad, because it usually still needs a separate directory for non-AWS apps

### Keycloak

* Good, because we run an open-source identity provider under our own control
* Bad, because we own its hosting, upgrades, security and availability

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/workforce-identity-provider).
