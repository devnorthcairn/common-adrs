# Let each application send its own email and notifications

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications send email and notifications?

Notifications reach customers directly, so delivery, branding and unsubscribe handling matter. A shared approach avoids each team solving deliverability and preferences again.

**Options considered:**

- A transactional email service
- A notification platform for all channels
- Our own shared notification service
- Each application sends its own (chosen)

## Decision

We will let each application send its own email and notifications.

_Add the reasons this answer fits your organization._

## Consequences

- Teams pick what suits them.
- Branding, preferences and unsubscribes are inconsistent across products.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/email-and-notifications).
