# groundwork-skills

**Do the groundwork, then let the agent build.**

Agent Skills for spec-first development with coding agents. You settle what to
build and how in four small docs per feature, and the agent writes the code,
one reviewed task at a time. The docs stay true to the code, and any session
can pick up where the last one stopped.

**Who it's for:** developers who already use a coding agent (Claude Code,
Codex, Cursor, Copilot, or similar) for most of their implementation, and
want it to stop making big decisions on its own.

**What you get:** five [Agent Skills](https://agentskills.io/specification),
one always-on rules file (`AGENTS.md`), four doc templates, and a worked
example. There's no package to install, and no tooling to adopt.

> Extracted from a workflow used to build a production mobile app, and
> rewritten in generic terms.

-----

## Why

Coding agents are fast. Left alone, they also tend to:

- start writing code before anyone has agreed what to build,
- copy the nearest file they can find, including the parts that are out of
  date,
- leave docs pointing at files, dates, and decisions that are no longer true.

The idea: humans settle **what** to build and **how**, and the agent does the
execution. A few plain markdown files per feature hold those decisions, so the
agent works from them instead of guessing.

## The four files

Each feature gets one folder under `docs/`:

| File | Layer | Answers |
|------|-------|---------|
| `spec.md` | Definition | What are we building, and how will we know it's done? |
| `plan.md` | Decision | How are we building it, and why that way? |
| `tasks.md` | Work | What's in progress, what's next, and what's done? |
| `files.md` | Reality | Which code does this feature actually own? |

Blank templates are in
[`skills/feature-spec/assets/`](skills/feature-spec/assets/). The
`feature-spec` skill copies them for you.

## The flow

```
brief ─▶ spec + plan ─▶ review ─▶ tasks + files ─▶ implement one task ─▶ review ─▶ commit
             ▲                                              │
             └────── update in place when things change ─────┘
```

1. **Spec the feature.** The agent interviews you one section at a time, and
   writes `spec.md` and `plan.md` as you answer. If you have a product brief,
   it fills in the product sections from that first.
2. **Generate tasks.** The agent breaks the plan into tasks that each fit one
   session and one reviewable merge request. Each task has a `Goal:` line: an
   end state, a command that proves it, and a list of files it may touch.
3. **Review the docs.** For a new feature, the first merge request contains
   only the four docs. Review the spec and the plan: if those are right, the
   tasks and code usually follow.
4. **Implement one task at a time.** The agent stops on any open question that
   blocks the task. Otherwise, it proposes a plan and waits for your approval.
   Then it implements, lints, tests, runs the Goal's proof command, and
   updates the docs. You review, and commit.
5. **Capture corrections.** When you correct the agent, it offers to turn the
   correction into a rule, so the next session doesn't repeat the mistake.

When requirements change, the spec and plan are updated in place, and the
change ripples into the tasks. There's one living spec per feature, never a
`spec-v2.md`.

For a bug fix, the agent fixes the code first, then updates any docs that
describe the affected behaviour. For a small change, the docs and code can go
in the same merge request.

See [`example/`](example/) for all of this on a made-up app, including an
excerpt of one implement-task session.

## Getting started

**Prerequisites:** a git repo, and a coding agent that reads a repo-level
instructions file. It works best with an agent that supports
[Agent Skills](https://agentskills.io/specification).

1. **Add the skills.** Copy each folder in [`skills/`](skills/) into your
   tool's skills directory. For Claude Code, that's `.claude/skills/` in your
   repo. For other tools, check their docs. Each folder is a complete skill,
   so you can take only the ones you want.
2. **Add the rules.** Copy [`AGENTS.md`](AGENTS.md) to your repo root, then
   check which file your tool reads:

   | Tool | Reads | What to do |
   |------|-------|------------|
   | Tools that support `AGENTS.md` | `AGENTS.md` | nothing more |
   | Claude Code | `CLAUDE.md` | add the line `@AGENTS.md` to `CLAUDE.md` |
   | Anything else | its own file | point it at `AGENTS.md`, or paste the contents in |

   File conventions change, so check your tool's docs.
3. **Fill in Project conventions** at the bottom of `AGENTS.md`: your lint and
   test commands, writing style, and which existing code to copy and which
   not to.
4. **Start.** Ask your agent: "Spec a feature called `<name>`." The
   `feature-spec` skill creates `docs/<name>/` and the `docs/README.md` index.

You're set up when the agent, asked "what are your rules for building a
feature?", describes spec before code, and lists the five skills.

| Skill | What it does |
|-------|--------------|
| [`feature-spec`](skills/feature-spec/SKILL.md) | interviews you, then writes the spec and plan |
| [`generate-tasks`](skills/generate-tasks/SKILL.md) | turns the spec and plan into a backlog and file manifest |
| [`implement-task`](skills/implement-task/SKILL.md) | does one task: plan, approval, code, verify, docs |
| [`capture-feedback`](skills/capture-feedback/SKILL.md) | turns a correction into a saved rule |
| [`feature-status`](skills/feature-status/SKILL.md) | reports progress across features |

If your tool doesn't support skills, it can still follow them: tell it to read
`skills/<name>/SKILL.md`.

## Adopting it in an existing codebase

You don't need to document everything first.

- Start with the next new feature, or the next change to an existing one.
- For a change to an existing feature, spec just that feature: describe what
  exists today, then add the change.
- Write a feature's `files.md` the first time you touch its code.
- Until a feature has docs, the bug-fix rule has nothing to update. That's
  fine.

## Optional: a docs check in CI

Because `files.md` maps files to features, a pipeline job can notice a changed
source file, find the feature that owns it, and fail if that feature's docs
weren't touched. It can also check that every backticked path in a doc
exists. This repo doesn't include one, so build it to fit your repo. Make the
job report how many files it compared, so a pass actually means something.

## Adapting it

This is deliberately small, so you can own it. Things that are safe to
change:

- section names and order in the templates (update the interview order in
  `skills/feature-spec/SKILL.md` to match),
- the doc markers (`_(planned)_`, `# inferred`),
- the task title verbs and the session size,
- whether tasks map one-to-one to merge requests.

Things to keep, because the workflow depends on them:

- the agent gets explicit approval before writing feature code,
- one living spec per feature,
- a `Goal:` line with a runnable proof and a file whitelist,
- docs updated as part of each task, not afterwards.

## What's in this repo

```
.
├── README.md           # this file
├── AGENTS.md           # always-on rules for the agent
├── skills/             # five Agent Skills (SKILL.md, plus references/ and assets/)
│   ├── feature-spec/   #   assets/ holds the four doc templates
│   ├── generate-tasks/ #   references/task-format.md
│   ├── implement-task/
│   ├── capture-feedback/
│   └── feature-status/
├── example/            # a worked example for a made-up app
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE             # CC BY 4.0
```

## Licence

© 2026 arielwolffe. Licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [`LICENSE`](LICENSE).

You can copy and adapt anything here, including `AGENTS.md`, the skills, and the templates,
for any purpose, as long as you give credit. For files you paste into your own
repo, a one-line comment is enough, e.g.
`<!-- Adapted from https://github.com/arielwolffe/groundwork-skills (CC BY 4.0) -->`.
