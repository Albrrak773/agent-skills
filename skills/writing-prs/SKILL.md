---
name: writing-prs
description: "Writes pull request titles and descriptions in one house style: an \"Area: outcome\" headline with no type prefix, a description that opens with the problem in plain words, how the change was checked, and a three-line Demo card. Use whenever opening, filing, creating, rewriting or updating a pull request, or when asked for a PR title or description, in any repo, including repos whose existing PRs follow other conventions."
license: MIT
metadata:
  author: Albrrak773
  version: "0.4.0"
---

# Writing PRs

Write for someone who has never seen the code and wasn't in the conversation. Use this style in
every repo, whatever earlier PRs look like, and write it while the change is still fresh.

## Title

`Area: what changed, as an outcome`, under about 70 characters.

- **Area**: the part of the product a reader would look for (`Checkout`, `Search`, `Billing`). Leave it
  out when the repo has only one.
- **No type prefix** (`feat:`, `fix(scope):`). The verb already says what kind of change it is.
- Say what's different for the person using it, not how it was built.

| Instead of | Write |
|---|---|
| `perf(server): negotiate permessage-deflate on the websocket` | `Server: cut websocket frame size by 70%+ with compression` |
| `fix(editor): keep the toolbar within the viewport` | `Editor: keep the toolbar on screen` |

## Description

```markdown
## Problem
Exports of large reports failed after about 10 minutes. The user saw an error and had to start
over.

## Fix
The export job now waits for the storage service's final status instead of giving up at a fixed
timeout.

## Checked
- Re-ran the export that failed twice: it completes in 12 minutes.
- Not checked: reports over 500 pages.

## Demo
- **Say it:** Large report exports used to fail after 10 minutes. Now they go through.
- **Show it:** 2 of 2 failed → 1 of 1 succeeds on the same report
- **Who it helped:** an account manager who hit it twice and lost 20 minutes
```

- **Problem** starts from what someone asked for or ran into. No file or function names.
- **Fix** says why the change solves the problem. The diff already shows what changed.
- **Checked** lists the evidence, and what wasn't checked.

## Demo card

Three lines for showing the change to someone in under a minute.

- **Say it**: one sentence to say out loud, outcome first, no jargon.
- **Show it**: the one thing that proves it. For a UI change, a before/after screenshot pair, or a
  short video when the feel matters. Otherwise a before → after number, or a small Mermaid diagram
  readable in five seconds. For backend work, show the effect (a failure that now succeeds, a
  number that moved), not the new table. Write `none` if nothing is worth showing.
- **Who it helped**: a real person and what it cost them before. Use a role ("an account manager"),
  not a name, in a public repo.

Screenshots and videos go in with `gh --attach`, which uploads local files into the PR
description. Reference each file in the body and pass it on the same command:

```sh
# body.md contains: ![Before](./before.png) ![After](./after.png)
gh pr create --title "..." --body-file body.md --attach ./before.png --attach ./after.png
```

`gh pr edit` takes the same flags. Each file has to be under 10 MB. Capture the real app; don't
attach anything showing real users' data.

End your reply to the user with the **Say it** line, and offer to explain how the change works.
