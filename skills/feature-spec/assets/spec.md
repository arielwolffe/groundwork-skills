# <Feature name> — spec

<One line: what this feature does and who it is for.>

Owners: @<handle>
Created: YYYY-MM-DD
Last updated: YYYY-MM-DD
Source: [<brief title>](<link>) — <status>, YYYY-MM-DD   ← delete if there's no brief

-----

## Overview

<Where this fits in the product, and the problem it solves. Link any related
feature specs. If content came from a brief, cite it: _Source: brief,
§Summary._>

## Acceptance criteria

- Goal: <End state, plus proof (a runnable command), plus all four
  constraints: the files that may change; don't delete, rewrite, or refactor
  unrelated code; add no new dependencies; `git status` shows only the
  whitelisted files. One paste-ready sentence.>
- Human-verified: <Checks an agent can't observe, such as on-device
  behaviour, an external console, or production metrics. Delete this line if
  every check can be automated.>

## Scope boundary

**In scope**

- <…>

**Out of scope**

- <…>

## User capabilities

- <What the user can do.>

## API capabilities

- <What the backend, API, or service can do. Write `None` if there's no
  backend change.>

## Entry points and routing

<How users or callers reach this feature: the page, screen, command, or
endpoint it adds; where it's reached from; whether it can be linked to
directly; and whether it needs authentication. One line is enough if it slots
into an existing area in the usual way.>

## Security risks and constraints

- <Data sensitivity, auth, rate limiting, compliance.>

## Non-functional requirements

- <Performance, accessibility, scalability, compliance.>

## Open questions

- <What isn't decided yet, and who needs to answer it.>
