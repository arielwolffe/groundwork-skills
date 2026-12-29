---
name: feature-status
description: Reports progress for one feature or every feature from docs/*/tasks.md, with counts of in-progress, backlog, and completed tasks, the active work, the next items, and optionally stale tasks. Use when the user asks for status, progress, what's in flight, what's next, or an overview of features.
license: CC-BY-4.0
metadata:
  version: "0.1"
---

# Feature status

Read-only: never edit any file.

## No feature given

1. Read `docs/README.md`. If it doesn't exist, list every `docs/*/` folder
   that has a `tasks.md`.
2. Count the tasks in each section of each `tasks.md`.
3. Show a table:

   ```
   | Feature | In progress | Backlog | Completed |
   |---------|-------------|---------|-----------|
   ```

4. Ask which feature to look at, or whether to start a new one.

## Feature given

1. If `docs/<feature>/tasks.md` doesn't exist, list the available features
   and ask which one the user meant.
2. Show:
   - the counts,
   - the full In progress section,
   - the first ten Backlog items (if there are more, say "and N more"),
   - any blocked tasks, with the question blocking each one.
3. Ask what to work on next.

## Stale tasks (optional)

Flag an In progress task as **stale** if no commit in the last seven days
touched a file listed in that feature's `files.md`. Check with:

```
git log --since="7 days ago" --name-only --format="" -- <files>
```
