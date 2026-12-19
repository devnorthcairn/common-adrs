# Send email and other notifications through one notification platform

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications send email and notifications?

Notifications reach customers directly, so delivery, branding and unsubscribe handling matter. A shared approach avoids each team solving deliverability and preferences again.

**Options considered:**

- A transactional email service
- A notification platform for all channels (chosen)
- Our own shared notification service
- Each application sends its own

## Decision

We will send email and other notifications through one notification platform.

_Add the reasons this answer fits your organization._

## Consequences

- Email, SMS, push and in-app messages share templates and preferences.
- It is another platform to pay for and depend on.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/email-and-notifications).
