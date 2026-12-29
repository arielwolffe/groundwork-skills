---
name: implement-task
description: Implements the next backlog task (or a named one) from docs/<feature>/tasks.md. It checks for blocking open questions, proposes a plan and waits for approval, writes the code, runs lint, the tests, and the task's Goal proof, then updates tasks.md, files.md, and spec.md. Use when the user asks to implement, build, pick up, start, or continue the next task for a feature.
license: CC-BY-4.0
compatibility: Needs git. Uses the lint and test commands from the repo's AGENTS.md (Project conventions).
metadata:
  version: "0.1"
---

# Implement a task

One task per run. Each run becomes one merge request. Never commit or push.

## Inputs

A feature name and, optionally, a description of the task to pick.

## Steps

1. **Read** `docs/<feature>/spec.md`, `plan.md`, `tasks.md`, and `files.md`.
   If any is missing, stop and suggest the `feature-spec` skill.
2. **Select** the first unchecked Backlog item, or the closest match to the
   user's description. If the Backlog is empty, say so and stop.
3. **Check for blockers.** If the task says `Blocked by:`, or an open question
   in the spec affects it, ask the user to resolve the question. Write the
   answer into the spec (and into Key decisions, if it's a decision), and
   unblock the task. Never guess.
4. **Plan.** Before you write any code, present:
   - the concrete steps,
   - the files you'll create or change, and why. They must be inside the
     task's Goal whitelist. If they can't be, say so and propose updating the
     task,
   - the commands you'll run, including the Goal's proof command.

   Wait for explicit approval. If the user redirects you, revise the plan and
   present it again. **After approval**, move the task to **In progress**.
5. **Implement.**
   - Read the existing code in the area first, and match its patterns, unless
     the repo's conventions mark a pattern as legacy. Then follow the
     documented pattern instead.
   - Keep the change minimal. Don't refactor surrounding code.
   - If you hit an undecided question, stop and ask. Don't decide it for the
     user.
6. **Verify**, in this order:
   1. lint,
   2. the tests related to the change. Fix anything that fails, and re-run,
   3. the task's Goal proof command,
   4. `git status`: only the whitelisted files have changed,
   5. the full test suite. Report unrelated failures, but don't fix them.

   Before you report a pass, confirm the run actually checked something. A
   pass that matched zero tests or files proves nothing.
7. **Update the docs:**
   - `tasks.md`: move the task to **Completed** (`[ ]` → `[x]`), and keep its
     full detail block,
   - `files.md`: add new files, and remove `_(planned)_` from any you created,
   - `spec.md`: if the behaviour now differs from what it says, update it,
     and bump `Last updated:` using `date +%F`.
8. **Summarise:**

   ```
   ## Done: <task title>

   Files changed:
   - path — created/modified — what it does

   Commands:
   - <command>: <result, e.g. pass, 12 tests>
   - git status: only whitelisted files changed

   Docs updated:
   - tasks.md: moved to Completed
   - files.md: <changes>

   Ready for review.
   ```

9. **Feedback.** If the user corrected you during the run, ask in one sentence
   whether to save the correction as a rule (the `capture-feedback` skill). If
   they didn't, don't ask.

## If the task is bigger than expected

Stop at a natural boundary. Leave the task In progress, with a note saying
what's done and what's left. Then summarise.
