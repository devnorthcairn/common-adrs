---
status: accepted
date: YYYY-MM-DD
---

# Support current browsers plus older versions our customers require

## Context and Problem Statement

Which browsers should our web apps support?

Browser support decides which web features we can use and how much testing every release needs. Writing it down settles arguments about old browsers before they come up.

## Considered Options

* Current versions of the major browsers
* Browsers used by a set share of our users
* Current browsers plus versions customers require
* One standard browser

## Decision Outcome

Chosen option: "Current browsers plus versions customers require", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because customers on managed or older devices are not left out
* Bad, because older browsers add testing and can hold back modern features

## Pros and Cons of the Options

### Current versions of the major browsers

* Good, because we can use modern web features with little extra testing
* Bad, because users on old or locked-down devices may be unable to use the app

### Browsers used by a set share of our users

* Good, because support follows real usage and is easy to explain
* Bad, because the list needs reviewing as usage data changes

### Current browsers plus versions customers require

* Good, because customers on managed or older devices are not left out
* Bad, because older browsers add testing and can hold back modern features

### One standard browser

* Good, because testing is simple
* Bad, because it only works where we control the devices people use

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/browser-support).
