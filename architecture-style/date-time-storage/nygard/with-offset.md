# Store dates and times as local time with their UTC offset

Date: YYYY-MM-DD

## Status

Accepted

## Context

**Question:** How should we store dates and times?

Inconsistent date and time handling causes subtle bugs around time zones and clock changes. A shared rule for storage and display avoids each service solving it differently.

**Options considered:**

- In UTC, converted for display
- In UTC with the original time zone
- As local time with its UTC offset (chosen)
- In local time without a zone

## Decision

We will store dates and times as local time with their UTC offset.

_Add the reasons this answer fits your organization._

## Consequences

- The local time and the exact moment are both kept in one value.
- Offsets don't capture daylight-saving rules for future times.

---

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/date-time-storage).
