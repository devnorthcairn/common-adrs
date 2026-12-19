---
status: accepted
date: YYYY-MM-DD
---

# Allow any open-source license, reviewing copyleft licenses first

## Context and Problem Statement

Which open-source licenses can we use in our software?

Open-source licenses carry obligations, from keeping notices to sharing source code. A clear policy, ideally checked automatically, avoids legal surprises when software is distributed or sold.

## Considered Options

* Permissive only, such as MIT or Apache 2.0
* Permissive and weak copyleft, such as LGPL or MPL
* An approved list kept by legal or security
* Any license, with copyleft reviewed first

## Decision Outcome

Chosen option: "Any license, with copyleft reviewed first", because {add the reasons this answer fits your organization}.

### Consequences

* Good, because teams have the widest choice
* Bad, because reviews depend on teams spotting copyleft licenses in their dependencies

## Pros and Cons of the Options

### Permissive only, such as MIT or Apache 2.0

* Good, because obligations are simple, mostly keeping notices
* Bad, because some useful libraries are ruled out

### Permissive and weak copyleft, such as LGPL or MPL

* Good, because more libraries are available
* Bad, because changes to weak copyleft libraries may have to be shared

### An approved list kept by legal or security

* Good, because legal risk is managed centrally and consistently
* Bad, because new licenses wait for review before teams can use them

### Any license, with copyleft reviewed first

* Good, because teams have the widest choice
* Bad, because reviews depend on teams spotting copyleft licenses in their dependencies

## More Information

Drafted from the [Decided ADR library](https://decisionrecords.app/adr/open-source-licenses).
