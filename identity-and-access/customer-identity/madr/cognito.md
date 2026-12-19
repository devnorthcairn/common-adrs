---
status: accepted
date: YYYY-MM-DD
---

# Use Amazon Cognito for customer sign-in

## Context and Problem Statement

How should customers and external users sign in?

Customer sign-in affects security, user experience and how personal data is held. Using one approach across products avoids repeated security work and gives customers a consistent experience.

## Considered Options

* Microsoft Entra External ID
* Auth0
* Amazon Cognito
* Firebase Authentication
* Keycloak
* Built into the application

## Decision Outcome

Chosen option: "Amazon Cognito", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because we get low-cost customer identity that integrates with AWS services
* Bad, because customising sign-in journeys takes more effort than with dedicated identity products

## Pros and Cons of the Options

### Microsoft Entra External ID

* Good, because customer identity sits alongside our Microsoft tenant and tooling
* Bad, because branding and user journeys follow what the service supports

### Auth0

* Good, because we get flexible sign-in flows and social logins with little code
* Bad, because costs grow with active users and premium features

### Amazon Cognito

* Good, because we get low-cost customer identity that integrates with AWS services
* Bad, because customising sign-in journeys takes more effort than with dedicated identity products

### Firebase Authentication

* Good, because sign-in for web and mobile apps is quick to set up
* Bad, because enterprise features such as fine-grained administration are limited

### Keycloak

* Good, because we keep full control over customer identity data and flows
* Bad, because we own hosting, scaling, security patches and availability

### Built into the application

* Good, because we have complete control over the experience
* Bad, because we take on password storage, account recovery and security risk ourselves

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/customer-identity).
