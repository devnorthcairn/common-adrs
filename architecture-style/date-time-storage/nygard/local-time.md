# Store dates and times in local time without a time zone

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we store dates and times?

Inconsistent date and time handling causes subtle bugs around time zones and clock changes. A shared rule for storage and display avoids each service solving it differently.

**Options considered:**

- In UTC, converted for display
- In UTC with the original time zone
- As local time with its UTC offset
- In local time without a zone (chosen)

## Decision

We will store dates and times in local time without a time zone.

_Add the reasons this answer fits your organization._

## Consequences

- It is simple when everything happens in one time zone.
- Times become ambiguous around clock changes or with users in other zones.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/date-time-storage).
