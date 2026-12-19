---
status: accepted
date: YYYY-MM-DD
---

# Let AI agents act on their own within defined limits

## Context and Problem Statement

What should AI agents be allowed to do on their own?

AI agents can take actions such as changing code, data or settings. Deciding how much they can do unsupervised sets the balance between productivity and the risk of mistakes or misuse.

## Considered Options

* Read and suggest only
* Act with approval for each action
* Act freely in test environments only
* Act on their own within set limits

## Decision Outcome

Chosen option: "Act on their own within set limits", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because routine work happens without waiting for people
* Bad, because limits, logging and the ability to undo actions must be in place first

## Pros and Cons of the Options

### Read and suggest only

* Good, because nothing changes without a person acting
* Bad, because people still do all the work of applying changes

### Act with approval for each action

* Good, because agents save effort while people stay in control
* Bad, because frequent approvals can turn into rubber-stamping

### Act freely in test environments only

* Good, because agents can work quickly where mistakes are cheap
* Bad, because promoting their work to production still needs people

### Act on their own within set limits

* Good, because routine work happens without waiting for people
* Bad, because limits, logging and the ability to undo actions must be in place first

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/ai-agent-permissions).
