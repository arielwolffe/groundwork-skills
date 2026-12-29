---
name: generate-tasks
description: Breaks an approved feature spec and plan into an ordered backlog of one-session tasks in docs/<feature>/tasks.md, each with a runnable Goal line and a file whitelist, and fills in the feature's files.md manifest. Use when a feature's spec.md and plan.md are written and the user wants tasks, a backlog, a work breakdown, or tickets.
license: CC-BY-4.0
metadata:
  version: "0.1"
---

# Generate tasks

## Inputs

A feature name. Read:

- `docs/<feature>/spec.md`
- `docs/<feature>/plan.md`
- `docs/<feature>/tasks.md` and `files.md`, if they already have content

If `spec.md` or `plan.md` is missing or entirely `TBD`, stop and suggest the
`feature-spec` skill.

## Steps

1. **List the work.** Find every discrete piece of work the spec and plan
   imply. Use the spec's acceptance criteria as a coverage checklist: every
   clause should map to at least one task.
2. **Size it.** Each task fits one session (roughly 30–60 minutes of agent
   work) and one reviewable merge request. Split anything bigger. Combine
   tasks that are trivially small.
3. **Order it by dependency**, so the first Backlog item is always next.
4. **Write the tasks** under **Backlog** in `tasks.md`, in the format in
   [references/task-format.md](references/task-format.md). Each `Goal:` covers
   that task alone, never the feature-wide goal.
5. **Mark blockers.** If an open question in the spec blocks a task, add
   `Blocked by: open question "<…>"` to that task.
6. **Build `files.md`:**
   - files the spec or plan names: no marker,
   - files you found by scanning the codebase that the spec and plan don't
     name: `# inferred`,
   - files that don't exist yet: `_(planned)_`.
7. **Review with the user.** Present both files and ask:
   - Is any task too big, or out of scope?
   - Should anything be reordered?
   - Is any file missing or wrong?

   Apply their changes and present again. Finish only when the user approves.

## Rules

- Never mark anything In progress or Completed here.
- Don't invent work the spec and plan don't support.
- Never leave a unit (a hook, util, component, or client method) that nothing
  calls. Its first caller is wired up in the same task, or in a named sibling
  task.
- Mark every backticked path that doesn't exist yet `_(planned)_`, in
  `tasks.md` as well as `files.md`.
