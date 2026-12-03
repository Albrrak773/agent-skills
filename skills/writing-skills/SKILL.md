---
name: writing-skills
description: Writes and reviews agent skills (SKILL.md files) against Anthropic's official skill-authoring best practices. Use whenever creating, editing, restructuring or reviewing any skill or SKILL.md, in any repo, including small edits and project skills under .claude/skills.
---

# Writing skills

A skill is read by a model that is already smart, while other content competes for the same
context. Every line has to earn its place: say what the model wouldn't do on its own, and why.

Source: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices and
https://code.claude.com/docs/en/skills. Fetch them when unsure; they change.

## Checklist

Copy this and tick it off before calling a skill done:

```
- [ ] name: lowercase-hyphens, ≤64 chars, gerund form (`writing-prs`, `launching-threads`)
- [ ] description: third person, says what it does AND when to use it, with the words a user
      would actually type; key use case first; ≤1024 chars; a little pushy (models under-trigger)
- [ ] body under 500 lines; reference files one level deep; files >100 lines get a contents list
- [ ] no explanations of things the model already knows
- [ ] no incident history, dates or "this went wrong on 11-28" (that's for a decision log)
- [ ] the why behind each non-obvious instruction, instead of MUST/NEVER/ALWAYS in caps
- [ ] one default per choice, with an escape hatch, not a menu of equal options
- [ ] consistent terms (pick "thread" or "run", not both)
- [ ] fragile or exact steps as exact commands or a script; judgment calls as heuristics
- [ ] multi-step workflows as numbered steps, with a copyable checklist if long
- [ ] templates for output formats; an input → output example where style matters
- [ ] doesn't repeat what CLAUDE.md/AGENTS.md already loads every session; points to it instead
- [ ] read once from the top as the model that will run it: is anything vague, or a surprise?
```

## How to write it

1. **Start from real runs.** Look at the transcripts or tasks where the skill was (or would have
   been) used, and what the user corrected. Write for those, then generalise. Don't fit it to one
   example.
2. **Draft the description first.** It's the only part always in context, and it decides whether
   the skill loads at all.
3. **Write the body as instructions, not a story.** Lead with what to do. Add the reason in a
   clause when it isn't obvious ("…because the thread starts with none of our conversation").
4. **Move bulk out.** Long templates, references and examples go in sibling files linked from
   SKILL.md. Deterministic work goes in a script the skill runs.
5. **Cut.** Reread it and delete every sentence the model would get right without it.
6. **Test when it matters.** Run the skill on two or three real tasks in a fresh agent, and
   compare with a run that doesn't have it. `skill-creator` has tooling for evals and description
   tuning.

## Claude Code frontmatter worth knowing

- `disable-model-invocation: true`: only the user can run it (use for skills with side effects).
- `user-invocable: false`: hidden from the `/` menu (background knowledge).
- `allowed-tools`, `argument-hint`, `paths` (load only for matching files), `context: fork`.
- Other agents (Codex, Gemini) read only `name` and `description`; keep the skill working without
  the rest.
