---
status: accepted
date: YYYY-MM-DD
---

# Send email and other notifications through one notification platform

## Context and Problem Statement

How should our applications send email and notifications?

Notifications reach customers directly, so delivery, branding and unsubscribe handling matter. A shared approach avoids each team solving deliverability and preferences again.

## Considered Options

* A transactional email service
* A notification platform for all channels
* Our own shared notification service
* Each application sends its own

## Decision Outcome

Chosen option: "A notification platform for all channels", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because email, SMS, push and in-app messages share templates and preferences
* Bad, because it is another platform to pay for and depend on

## Pros and Cons of the Options

### A transactional email service

* Good, because delivery, bounces and reputation are handled for us
* Bad, because each new channel, such as SMS or push, needs another service

### A notification platform for all channels

* Good, because email, SMS, push and in-app messages share templates and preferences
* Bad, because it is another platform to pay for and depend on

### Our own shared notification service

* Good, because templates, preferences and logging work the same across applications
* Bad, because we build and run it, including delivery problems

### Each application sends its own

* Good, because teams pick what suits them
* Bad, because branding, preferences and unsubscribes are inconsistent across products

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/email-and-notifications).
