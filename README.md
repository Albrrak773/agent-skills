# agent-skills

[Agent Skills](https://agentskills.io/specification) for Claude Code.

| Skill | What it does |
| --- | --- |
| [`arabic-copy`](skills/arabic-copy) | Write Arabic UI copy in business-casual Saudi Najdi. Kills the stiff, translated, "AI-sounding" register that MSA-by-default produces, without swinging to copy that's curt or accusing. |
| [`form-design`](skills/form-design) | Design and review forms. The three guidance layers (helper text, placeholder, validation), when to validate on blur vs in real time, field ordering and width, and an accessibility-aware field anatomy. |
| [`mock`](skills/mock) | Build throwaway HTML mocks that answer one design question before anything is built: 2-3 genuinely different variants to flip between, or a clickable demo of a flow or state model. Uses the product's real tokens, screenshots every variant at several widths, and records what was decided. |
| [`notion-page-design`](skills/notion-page-design) | Design readable Notion pages with native callouts, date mentions, tables, Mermaid diagrams, and collapsible detail. Uses blue page icons for DragPath and avoids redundant parent backlinks. |
| [`work-report`](skills/work-report) | Turn a range of merged PRs into a visual report: every thing shipped numbered, real before/after screenshots for UI changes, before/after diagrams for architecture changes, and a "why it's better" box backed by numbers from the PRs. Published as an Artifact or one self-contained HTML file. |
| [`writing-prs`](skills/writing-prs) | Write pull request titles and descriptions in one house style: an `Area: outcome` title with no `feat:` prefix, a description that opens with the problem in plain words and says how the change was checked, and a three-line demo card for showing it to someone in under a minute. |

## Install

As a plugin marketplace (installs every skill in the repo):

```
/plugin marketplace add Albrrak773/agent-skills
```

Or drop a single skill in by hand:

```
git clone https://github.com/Albrrak773/agent-skills
cp -r agent-skills/skills/arabic-copy ~/.claude/skills/
```

`~/.claude/skills/` makes it available everywhere; a project's own `.claude/skills/` scopes it to that repo.

## About `arabic-copy`

Most Arabic written by an LLM lands in a formal MSA register that reads translated, and the usual correction overshoots into copy that barks at the user. The skill separates those two problems:

- **Register** - business-casual Najdi, with the rule that dialect lives in function words (`تبي`, `الحين`, `عشان`) rather than in swapping out verbs that are already natural. One register per string, never MSA and dialect in the same sentence.
- **Tone** - never blame or command the user. Politeness markers aren't banned; they're context-dependent, and the skill maps which contexts take them.

Plus the dialect-leak table (Egyptian/Levantine/Hejazi words that sneak in), a kill list of genuine translationese, and a carve-out keeping legal text in MSA.

## About `form-design`

Forms fail in predictable ways: the label lives in the placeholder and vanishes on the first keystroke, errors fire before the user has finished typing, and every field is stretched to the same width regardless of what goes in it. The skill separates the three guidance layers that usually get collapsed into one, and pins down validation timing (blur for simple fields, debounced real-time for complex formats, submit as the backstop).

Also covers single-column layout, ordering fields the way a person thinks rather than the way the table is shaped, `<fieldset>` grouping, correct input `type` and `autocomplete` values, and a review checklist.

## About `mock`

Asking an agent for "a few options" usually gets the same layout three times in different colours. The skill starts from one written question, picks directions along a named axis (layout, hierarchy, density, interaction model, disclosure), and rejects any pair that differs only in styling. Each variant is a full page inside the product's real frame and tokens, with real content and nothing the system couldn't know.

- **Variants or a logic demo.** "What should this look like?" gets variants; "does this flow make sense?" gets one clickable page with the rules in pure functions and scenario tabs for the awkward cases.
- **Tooling that stays out of the design.** A shared index page and a small prev/next bar driven by one `variants.js` manifest, plus `scripts/shoot.mjs`, which screenshots every variant at each width and reports overflow, broken images and script errors.
- **A record.** Decisions go into the manifest, dated, so the folder doubles as the handoff.

## About `work-report`

A pile of merged PRs doesn't tell anyone what changed, and a changelog of titles tells them less.
The skill groups PRs into the outcomes they delivered, numbers each one, and shows it the way it
can be seen:

- **UI changes as real screenshots**, captured from the code before the range and after it,
  running side by side on your machine. Never mocked, never redrawn.
- **Architecture changes as before/after diagrams**: flowcharts for who does what, sequence
  diagrams for races and transactions, data-ownership diagrams for "who stores what".
- **Every claim proven** with a number taken from the PRs' own verification, production findings
  or git. No estimates.
- **Layered for two readers**: a plain paragraph a non-engineer follows, and a collapsed technical
  detail an engineer can go deep in.

Project specifics (how to run the app, sign in, seed data safely, what must never be clicked)
live in a small profile inside each project, built on the first run, so the skill stays generic.
It ships with scripts for every mechanical step: gathering the PR range, scaffolding the page,
capturing and compressing screenshots, validating the finished report, and producing a single-file
version when there's no Artifact tool. [`assets/example`](skills/work-report/assets/example) is a
complete report for a fictional product.

## About `writing-prs`

Agent-written PRs tend to describe the diff: which files moved, which functions were added. The reader wanted to know what was broken and whether it's fixed. The skill sets one style that holds in every repo, whatever earlier PRs look like:

- **Title as an outcome.** `Area: what's different for the user`, no conventional-commit prefix, with before/after examples.
- **Problem, Fix, Checked.** The problem in plain words with no file names, why the fix solves it, and the evidence, including what wasn't checked.
- **A demo card.** One sentence to say out loud, the one thing that proves it (a screenshot pair, a before → after number, a small diagram), and who it helped. Screenshots go straight into the PR with `gh --attach`.

## License

MIT
