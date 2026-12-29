# Ingesting a brief

Use this when the user gives a brief (a PRD, an issue, a design doc) with the
feature. The aim is to pre-fill the **product** half of `spec.md`, so the
interview can focus on technical decisions.

## Steps

1. **Read it in full.** If you can't open the link or path, stop and tell the
   user what you tried. Never guess what a brief says.
2. **Check it's ready.** If it's marked as a draft or not signed off, say so,
   and confirm the user wants to spec against it.
3. **Map the content onto `spec.md`:**

   | Brief content | spec.md section |
   |---------------|-----------------|
   | Title, summary, audience | One-line description |
   | Summary, problem statement, goals, timeline | Overview |
   | User stories, user-facing requirements | User capabilities |
   | API, data, or third-party requirements | API capabilities |
   | In scope / out of scope | Scope boundary |
   | Security and privacy | Security risks and constraints |
   | Performance, accessibility, compliance | Non-functional requirements |
   | Open questions | Open questions (carry them all over, unresolved) |
   | Constraints, dependencies, assumptions | Notes for `plan.md`, to confirm in the interview |

4. **Rewrite, don't paste.** Follow the repo's writing conventions.
5. **Cite the source** under each section you pre-fill, e.g.
   `_Source: brief, §Scope._`
6. **Don't invent.** Leave anything the brief doesn't cover as `TBD`. Never
   pre-fill Acceptance criteria, Entry points and routing, or any of
   `plan.md`. Those come out of the interview.
7. **Treat product goals as context, not acceptance criteria.** Business
   metrics from the brief go in the Overview. The `Goal:` line is technical,
   and comes out of the interview.
8. **Summarise** before you start the interview: whether the brief is a draft
   or ready, which sections you pre-filled, which are `TBD`, and how many open
   questions carried over.
