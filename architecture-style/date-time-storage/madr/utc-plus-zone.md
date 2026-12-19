---
status: accepted
date: YYYY-MM-DD
---

# Store dates and times in UTC alongside the original time zone

## Context and Problem Statement

How should we store dates and times?

Inconsistent date and time handling causes subtle bugs around time zones and clock changes. A shared rule for storage and display avoids each service solving it differently.

## Considered Options

* In UTC, converted for display
* In UTC with the original time zone
* As local time with its UTC offset
* In local time without a zone

## Decision Outcome

Chosen option: "In UTC with the original time zone", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because times compare correctly and can still be shown as the user entered them
* Bad, because every date field needs a second value kept in step

## Pros and Cons of the Options

### In UTC, converted for display

* Good, because times compare and sort correctly across servers and regions
* Bad, because the user's original time zone is lost unless stored separately

### In UTC with the original time zone

* Good, because times compare correctly and can still be shown as the user entered them
* Bad, because every date field needs a second value kept in step

### As local time with its UTC offset

* Good, because the local time and the exact moment are both kept in one value
* Bad, because offsets don't capture daylight-saving rules for future times

### In local time without a zone

* Good, because it is simple when everything happens in one time zone
* Bad, because times become ambiguous around clock changes or with users in other zones

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/date-time-storage).
