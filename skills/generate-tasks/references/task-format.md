# Task format

## Layout of tasks.md

```markdown
# <Feature name> — tasks

The first item in Backlog is always the next task.

-----

## In progress

_None yet._

## Backlog

- [ ] **...**

## Completed

_None yet._
```

## One task

```markdown
- [ ] **Short imperative title**
  - What this task does and why (1–2 sentences)
  - Blocked by: open question "<…>"            ← only if blocked
  - Files: `path/to/file.ts`, `path/to/new-file.ts` _(planned)_
  - Tests: `path/to/new-file.test.ts` _(planned)_ — the cases covered
  - Done: an observable condition, including the tests passing
  - Goal: <end state>, proven by <command> exiting 0. Constraints: change only
    <whitelist>; don't delete, rewrite, or refactor unrelated code; add no new
    dependencies; `git status` shows only those files.
```

- Start the title with a verb (e.g. Add, Build, Wire, Create, Update,
  Register, Remove).
- Tests belong in the task itself. Never create a separate "add tests" task.
- `Done` must be checkable, and must include the tests passing.

## The Goal line

One sentence, written so an agent can keep working until it holds:

- **End state**: what's true when the task is done. It mirrors `Done`.
- **Proof**: preferably a command whose output the agent can read. If only a
  human can check it, mark the goal `(human-verified)` and say what to check.
- **Constraints**: every Goal includes all four of these:
  1. the whitelist of files that may change,
  2. "don't delete, rewrite, or refactor unrelated code",
  3. "add no new dependencies",
  4. "`git status` shows only the whitelisted files".

Don't put a turn or time limit in the Goal. The proof is the stopping
condition.

## Example

```markdown
- [ ] **Add the list-open-loans endpoint**
  - `GET /loans?status=open` returns the user's open loans, overdue first.
  - Files: `server/src/loans/router.ts`
  - Tests: `server/src/loans/router.test.ts` — ordering, scoping to the user,
    and an empty list
  - Done: the endpoint returns loans in the specified order, and the tests pass
  - Goal: `GET /loans?status=open` returns only the caller's open loans,
    overdue first, proven by `cd server && npm test -- loans` exiting 0.
    Constraints: change only `server/src/loans/router.ts` and its test; don't
    delete, rewrite, or refactor unrelated code; add no new dependencies;
    `git status` shows only those two files.
```
