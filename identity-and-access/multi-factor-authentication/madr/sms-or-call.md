---
status: accepted
date: YYYY-MM-DD
---

# Allow text message or phone codes for staff sign-in

## Context and Problem Statement

How should staff prove who they are when signing in?

Stolen passwords are behind most account compromises. Agreeing how staff prove their identity sets the baseline every system and supplier must support.

## Considered Options

* Phishing-resistant methods
* Authenticator app with number matching
* Text message or phone call codes
* Extra checks only when risk is high

## Decision Outcome

Chosen option: "Text message or phone call codes", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because it works for almost everyone with little training
* Bad, because codes can be intercepted or redirected, so protection is weaker

## Pros and Cons of the Options

### Phishing-resistant methods

* Good, because passkeys or security keys block most account takeover attacks
* Bad, because some devices and legacy apps need extra set-up or replacement

### Authenticator app with number matching

* Good, because it is strong, familiar and works on any smartphone
* Bad, because determined phishing can still trick some users

### Text message or phone call codes

* Good, because it works for almost everyone with little training
* Bad, because codes can be intercepted or redirected, so protection is weaker

### Extra checks only when risk is high

* Good, because most sign-ins are smooth
* Bad, because protection depends on risk detection, which can miss attacks

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/multi-factor-authentication).
