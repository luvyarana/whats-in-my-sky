# Requirements

## Problem
[User, current workaround, frequency and impact. Separate observations from assumptions.]

## Functional requirements
Copy this block for each action.

A visitor is anyone with the link. A member is signed in. A reviewer checks claims and wrong answers.

### Visitor

- F01: As a visitor, I want to set a place using phone location, search or a map pin so that the answer is for where I was.
- Given the start page, when I pick a place, then its name is shown and every answer uses it.
- Failure case: If phone location is refused or fails, the app asks me to search or drop a pin instead.

- F02: As a visitor, I want to choose Hindi or English so that I can read the answer easily.
- Given any page, when I switch the language, then all text on the page changes and what I typed stays.
- Failure case: If a text has no Hindi version, the app shows it in English and marks it.

## Quality and access
- N01: [metric, target, workload and measurement method]
- Access: [who can read or change which records? How will you test it?]

## Scope
- Required for v1: [items]
- Deferred: [items and reasons]
