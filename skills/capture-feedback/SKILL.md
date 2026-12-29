---
name: capture-feedback
description: Turns a correction, review comment, or confirmed approach into a short rule saved where future sessions will see it, such as the repo's AGENTS.md conventions, a feature's plan.md Key decisions, or the agent's personal memory. Use after the user corrects the agent ("no, not like that", "always do X", "never do Y"), pushes back in review, or asks to remember a lesson.
license: CC-BY-4.0
metadata:
  version: "0.1"
---

# Capture feedback

## When to offer it

After a correction, review pushback, workflow guidance ("always do X"), or a
non-obvious approach the user confirmed. Acknowledge the point plainly, then
ask in one sentence: "Want me to save this as a rule?"

Don't offer it for typos, one-off decisions, or anything an existing rule
already covers.

## Steps

1. **If the feedback isn't clear yet**, ask at most two questions:
   - What was wrong, and what's the correction?
   - Why does it matter?
2. **Pick the destination:**

   | Type | Destination |
   |------|-------------|
   | Project convention (applies to everyone) | the **Project conventions** section of the repo's `AGENTS.md` (or the repo's rules file) |
   | Personal preference | the agent's personal instructions or memory, if it has them. Otherwise, ask the user where to put it |
   | Decision about one feature | that feature's `docs/<feature>/plan.md`, as a Key decisions row |

3. **Check for duplicates.** Read the destination first. Update an existing
   rule rather than adding a near-copy.
4. **Write it in one to three sentences**, the rule first and then the reason:

   ```
   - Do X instead of Y when Z. Reason: <why>.
   ```

5. **Confirm** in one sentence: what you wrote, and where.

## Rules

- Write only what the user said. Don't extrapolate.
- Never save secrets or personal data.
