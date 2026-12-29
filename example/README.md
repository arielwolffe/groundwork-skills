# Example: Shelfie

**Shelfie** is a made-up web app for tracking a personal book collection. It
has a TypeScript front end (`web/`) and a small TypeScript API (`server/`).

This folder shows one Shelfie feature, `book-loans`, partway through delivery.
The code paths refer to a fictional codebase, so none of them exist here.
Within the example, paths marked `_(planned)_` are the ones Shelfie hasn't
built yet.

```
example/
├── README.md               # this file
├── implement-task-run.md   # an excerpt of one implement-task session
└── docs/
    └── book-loans/
        ├── spec.md
        ├── plan.md
        ├── tasks.md
        └── files.md
```

## How it got here

1. **Merge request 1: docs only.** The spec interview produced the four files,
   with every task in Backlog. The team reviewed the spec and the plan before
   any code was written.
2. **Merge request 2: the first task.** The loans table and create/close
   endpoints. It's now under Completed in `tasks.md`.
3. **Merge request 3, in progress: the "Lend this book" dialog.** The docs here are a
   snapshot taken partway through that session. See
   [`implement-task-run.md`](implement-task-run.md) for the whole session.

The reminder job is blocked by an open question in the spec, so it can't be
picked up until product answers it.

## What to look at

- The spec's single feature-wide `Goal:` compared with the narrower Goal on
  each task. Each task Goal has its own whitelist, and all four constraints.
- `files.md`: files the plan names have no marker, `getBook.ts` was found by
  scanning (`# inferred`), and unbuilt files are `_(planned)_`.
- The Key decisions table: the database constraint that stops a double click
  creating two loans.
- A blocked task, and the open question blocking it.
