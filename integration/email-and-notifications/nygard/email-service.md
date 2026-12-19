# Send email through a transactional email service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications send email and notifications?

Notifications reach customers directly, so delivery, branding and unsubscribe handling matter. A shared approach avoids each team solving deliverability and preferences again.

**Options considered:**

- A transactional email service (chosen)
- A notification platform for all channels
- Our own shared notification service
- Each application sends its own

## Decision

We will send email through a transactional email service.

_Add the reasons this answer fits your organization._

## Consequences

- Delivery, bounces and reputation are handled for us.
- Each new channel, such as SMS or push, needs another service.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/email-and-notifications).
