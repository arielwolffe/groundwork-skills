---
name: feature-spec
description: Starts a new feature by interviewing the user one section at a time and writing docs/<feature>/spec.md and plan.md, plus empty tasks.md and files.md, from templates. Can pre-fill the product sections from a brief, PRD, issue, or design doc. Use when the user wants to spec, scope, define, or plan a new feature, or change an existing feature's behaviour, before any code is written.
license: CC-BY-4.0
compatibility: Needs git and a shell with `date`. Works with any agent that supports Agent Skills.
metadata:
  version: "0.1"
---

# Feature spec

Turn a feature idea into an approved spec and plan before any code is written.
Never start implementing during this skill.

## Inputs

- A feature name, used as the `docs/<feature-name>/` slug (kebab-case). If the
  user gives only a description, propose a slug and confirm it.
- Optionally, a brief: a link or path to a PRD, issue, or design doc.

## Setup

1. Check whether an existing feature already owns this capability. Search
   `docs/*/spec.md` for the affected screens, endpoints, and data, and check
   which `docs/*/files.md` lists the files you'd touch.
   - If it extends an existing feature, update that feature's docs instead,
     and stop creating new ones.
   - If it builds on one, link that feature's spec from the new Overview.
   - If you can't tell, ask the user, and say what the alternative is.
2. If `docs/<feature-name>/` already exists, ask whether to resume or
   overwrite.
3. Ask the user for the owner handle. Suggest one from `git config
   user.email`. Get the date by running `date +%F`, and never write a relative
   or guessed date.
4. Create `docs/<feature-name>/` with four files copied from this skill's
   templates:
   - [assets/spec.md](assets/spec.md)
   - [assets/plan.md](assets/plan.md)
   - [assets/tasks.md](assets/tasks.md)
   - [assets/files.md](assets/files.md)

   Fill in `Owners:`, `Created:`, and `Last updated:`. Fill in the `Source:`
   line if there's a brief, and delete it if there isn't.
5. Add a line for the feature to `docs/README.md`, creating the file if
   needed.

## If there's a brief

Follow [references/ingesting-a-brief.md](references/ingesting-a-brief.md)
before you start the interview.

## Interview

Go through the sections **one at a time**, in this order:

| # | Section | File |
|---|---------|------|
| 1 | One-line description | spec |
| 2 | Overview | spec |
| 3 | Acceptance criteria (rough draft) | spec |
| 4 | Scope boundary | spec |
| 5 | User capabilities | spec |
| 6 | API capabilities | spec |
| 7 | Entry points and routing | spec |
| 8 | Security risks and constraints | spec |
| 9 | Non-functional requirements | spec |
| 10 | Open questions | spec |
| 11 | Approach | plan |
| 12 | Key decisions | plan |
| 13 | Dependencies | plan |
| 14 | Known tradeoffs | plan |
| 15 | Acceptance criteria (finalise) | spec |

For each section:

1. Explain in one sentence what belongs in it.
2. If you pre-filled it from a brief, show it and ask the user to confirm or
   correct it. Otherwise, explore the codebase first. If you can infer an
   answer, present it for the user to confirm.
3. Ask specific, focused questions. Where it helps, offer a few options.
4. Wait for the answer before moving on.
5. Write the answer into the file straight away.

If the user says "skip" or "TBD", write `TBD` and move on. Never delete a
template section.

### What good looks like

- **Acceptance criteria:** a `Goal:` line written as one sentence. It gives the
  end state, a runnable proof command, and all four constraints: the files
  that may change; don't delete, rewrite, or refactor unrelated code; add no
  new dependencies; `git status` shows only the whitelisted files. Add a
  `Human-verified:` line for checks no command can make. Draft it at step 3,
  and finalise it at step 15, once the plan has settled the files and proof.
- **Approach:** which area of the code the feature lives in, and exactly
  where it touches code that other features depend on. Keep those touches
  small.
- **Key decisions:** a `Decision | Option chosen | Reason` table.
- **Open questions:** each with an owner. Don't answer them yourself.

Spend most of the effort on the acceptance criteria and the plan. Where the
technical design has to diverge from the brief, record the divergence and
flag it to the brief's owner rather than silently overriding the brief.

## Finish

Tell the user:

- which sections are complete, and which came from the brief,
- which are `TBD`,
- any divergence from the brief,
- that the next steps are reviewing the spec and plan (for a new feature,
  ideally as a docs-only merge request), then running the `generate-tasks`
  skill.

## Rules

- Don't invent capabilities that neither the user nor the brief stated.
- Follow the repo's writing conventions (see its `AGENTS.md`, if there is
  one).
- When you edit `spec.md` later, bump `Last updated:`. Never change
  `Created:`.
