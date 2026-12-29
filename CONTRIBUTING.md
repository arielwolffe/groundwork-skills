# Contributing

Suggestions are welcome, especially from people who have tried this workflow
on a real project.

- **Found something unclear or contradictory?** Open an issue. Quote the file
  and line, and say what you expected.
- **Changing a rule or a skill?** Update every copy of it in the same change.
  Some rules appear in both `AGENTS.md` and a skill, because each skill must
  work on its own: the Goal constraints, real dates, and `_(planned)_`. Update
  the templates in `skills/feature-spec/assets/` and the example too. Readers
  copy the example, not the rule.
- **Skills follow the [Agent Skills spec](https://agentskills.io/specification).**
  `name` matches the folder name, and the `description` says what the skill
  does and when to use it. Keep `SKILL.md` under 500 lines, and link
  `references/` and `assets/` files only one level deep. Validate with
  `skills-ref validate skills/<name>`.
- **Adding an idea from your own use?** Say what went wrong without it. Every
  rule here exists because something kept happening.

Keep the writing plain: short sentences, active voice, no jargon specific to
one project.
