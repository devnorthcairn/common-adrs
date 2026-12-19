# Store dates and times in UTC and convert them for display

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we store dates and times?

Inconsistent date and time handling causes subtle bugs around time zones and clock changes. A shared rule for storage and display avoids each service solving it differently.

**Options considered:**

- In UTC, converted for display (chosen)
- In UTC with the original time zone
- As local time with its UTC offset
- In local time without a zone

## Decision

We will store dates and times in UTC and convert them for display.

_Add the reasons this answer fits your organization._

## Consequences

- Times compare and sort correctly across servers and regions.
- The user's original time zone is lost unless stored separately.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/date-time-storage).
