# Build our own shared notification service

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should our applications send email and notifications?

Notifications reach customers directly, so delivery, branding and unsubscribe handling matter. A shared approach avoids each team solving deliverability and preferences again.

**Options considered:**

- A transactional email service
- A notification platform for all channels
- Our own shared notification service (chosen)
- Each application sends its own

## Decision

We will build our own shared notification service.

_Add the reasons this answer fits your organization._

## Consequences

- Templates, preferences and logging work the same across applications.
- We build and run it, including delivery problems.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/email-and-notifications).
