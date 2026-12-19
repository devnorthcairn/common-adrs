# Store dates and times in UTC alongside the original time zone

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we store dates and times?

Inconsistent date and time handling causes subtle bugs around time zones and clock changes. A shared rule for storage and display avoids each service solving it differently.

**Options considered:**

- In UTC, converted for display
- In UTC with the original time zone (chosen)
- As local time with its UTC offset
- In local time without a zone

## Decision

We will store dates and times in UTC alongside the original time zone.

_Add the reasons this answer fits your organization._

## Consequences

- Times compare correctly and can still be shown as the user entered them.
- Every date field needs a second value kept in step.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/date-time-storage).
