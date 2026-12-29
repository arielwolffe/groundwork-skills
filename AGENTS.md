# AGENTS.md

Always-on rules for a coding agent working in a repo that uses groundwork, a
spec-first workflow. The step-by-step procedures live in the skills
(`skills/`). This file holds the rules that apply in every session.

Copy this file into your repo root (see the README for which file name your
tool reads), then fill in **Project conventions** at the bottom.

-----

## 1. Spec before code

This applies to **features**: new capabilities, or changes to user-facing
behaviour.

Do not write or change feature code until the user has reviewed and approved
the relevant spec.

1. Create or update the spec in `docs/<feature-name>/spec.md` (the
   `feature-spec` skill).
2. Present it to the user for review.
3. Wait for explicit approval before writing any code.
4. Implement only what the approved spec describes (the `implement-task`
   skill).
5. Make sure the docs are up to date, the tests pass, and linting succeeds.
6. Wait for human review before committing. Never commit or push unless the
   user asks you to.

If you don't know something, stop and ask. Never make an unrecorded decision
on the user's behalf.

### Fixes are different

For a fix (bug fix, regression, config correction), do **not** write a spec or
ask for approval first. Make the fix. Then check whether the existing docs need
updating:

- If the fix changed user-facing behaviour, update that feature's `spec.md`.
- If it involved an implementation decision worth keeping, add it to `plan.md`.
- If it matches a task, move that task to Completed in `tasks.md`.
- If no feature docs describe the behaviour, no doc update is needed.

Don't create new docs for a fix. Only update the ones that already exist.

## 2. Docs structure

```
docs/
├── README.md            # index: one line per feature, linking its spec
└── <feature-name>/
    ├── spec.md          # definition layer: what, and how we'll know it's done
    ├── plan.md          # decision layer: how, and why that way
    ├── tasks.md         # work layer: in progress, backlog, completed
    └── files.md         # reality anchor: the source files this feature owns
```

- One feature gets one folder, not one folder per capability inside it.
- Before creating a new feature folder, check whether an existing feature
  already owns the capability. If it does, extend that feature's docs. If
  you can't tell, ask the user.
- A feature that builds on another links to that feature's spec.

## 3. Keeping docs true

- **One living spec per feature.** When requirements change, update the
  existing `spec.md` and `plan.md` so they describe the current state, then
  update the affected tasks. Record the change as a new row in Key decisions.
  Never create `spec-v2.md`.
- **Real dates only.** Every date you write is the real `YYYY-MM-DD` from
  `date +%F`. Never write "today", "recently", or a guessed date.
- **`Last updated:` tracks the spec.** Bump it when you edit `spec.md`, but not
  for `tasks.md` or `files.md` changes. Never touch `Created:`.
- **Paths must resolve.** Every backticked path in a doc points at a file that
  exists, or is marked `_(planned)_` on the same line. Assets (images, PDFs)
  must be committed. They have no `_(planned)_` exemption.
- **Touch a doc, own its paths.** When you edit a doc, fix any broken
  references in it.
- **Reactive `files.md`.** When you create or change a source file, check
  which `docs/*/files.md` lists it. That tells you which feature you're
  working in. If a new file belongs to a feature, but it's ambiguous which one,
  ask, then add it. Skip general config, CI, and shared infrastructure.
- **When unsure, it's Backlog.** Mark a task Completed only when there's clear
  evidence: working code, passing tests, or explicit confirmation.
- **Don't update docs speculatively.** Only record what's actually built.
- **Never delete a template section**, even an empty one. Write `TBD` so the
  gap stays visible.
- **Check your checker.** Before you report that any check passed, confirm it
  actually checked something. A pass that matched zero files proves nothing.

## 4. Tasks

- Every task has a `Goal:` line: an end state, a runnable proof, and four
  constraints (a file whitelist; don't delete, rewrite, or refactor unrelated
  code; add no new dependencies; `git status` shows only the whitelisted
  files). The full format is in the `generate-tasks` skill.
- Tests are part of the task that needs them, never a separate task.
- No unconsumed units: anything a task creates for others to use gets its
  first caller in the same task, or in a named sibling task.

## 5. Skills

| Skill | Use it when |
|-------|-------------|
| `feature-spec` | starting or changing a feature: interview, then spec and plan |
| `generate-tasks` | the spec and plan are approved, and you need a backlog |
| `implement-task` | picking up the next task |
| `capture-feedback` | the user corrects you, or asks you to remember something |
| `feature-status` | the user asks what's in progress or what's next |

If your tool doesn't load skills, read `skills/<name>/SKILL.md` and follow it.

-----

## Project conventions

Fill this in for your repo. The skills refer to this section, and corrections
that apply to everyone get added here.

- **Writing style:** <language and spelling, heading case, tone>
- **Commands:** <lint command, unit test command, full suite command>
- **Preferred patterns:** <which existing code to copy, e.g. "new screens
  follow `src/settings/`">
- **Legacy patterns:** <what not to copy, even if it's nearby>
- **Rules learned:** <one bullet per captured correction>
