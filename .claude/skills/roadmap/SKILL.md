---
name: roadmap
description: Check `docs/ROADMAP.md` against GitHub milestones/issues using the `gh` CLI. In `status` mode, print a report of scope prose that has no issue and of issue numbers cited in the doc that have closed or moved, without touching either side. In `push` mode, open GitHub issue stubs for any scope mentioned in ROADMAP.md that doesn't yet have an issue. Use this when the caller asks to "sync the roadmap" or "check the roadmap", or when a PR changes scope language without touching issues.
---

# roadmap

A small, deliberate check. GitHub milestones and issues are the source of
truth for what is scheduled and how far along it is. `docs/ROADMAP.md`
holds the goals, the scope of each milestone, and the non-goals, plus the
*why*. It carries no list of open issues, so there is nothing to
regenerate. This skill reports where the prose and GitHub disagree.

## Modes

Invoke with one of:

- `/roadmap status` — print a report. No file edits, no GitHub writes.
  Default mode when in doubt.
- `/roadmap push` — open GitHub issue stubs for scope mentioned in
  `docs/ROADMAP.md` that doesn't yet have an issue. Always confirms with
  the caller before creating issues.

## Required context

Before doing anything, gather:

```bash
# Milestones
gh api repos/:owner/:repo/milestones --jq '.[] | {number, title, state, open_issues, closed_issues}'

# Issues per milestone (run once per milestone)
gh issue list --milestone "<milestone title>" --state all \
    --json number,title,state,labels --limit 100
```

Then `Read` `docs/ROADMAP.md`. Identify the three milestone sections
(v0.1, v0.2, v0.3) and, inside each, the "Scope" prose and the issue
numbers it cites.

## `status` mode

Produce a short report in three parts:

1. **Stale references.** For every issue number the doc cites, compare
   the prose around it with the issue on GitHub. Flag a number that the
   prose describes as work still to do but that is closed, and a number
   cited under one milestone's section but assigned to another
   milestone. A closed issue cited as history ("removed in", "done in")
   is fine.
2. **Scope language without issues.** Skim each milestone's "Scope"
   prose for bullets that describe concrete work items. For each one,
   check whether an open issue on the milestone plausibly covers it (by
   keyword match against issue title). Flag prose bullets with no
   matching issue.
3. **Summary line.** One of:
   - `IN SYNC` — no stale references, no orphaned scope.
   - `DRIFT` — the prose cites issues that closed or moved. The prose
     needs a hand edit.
   - `ORPHANED` — scope language has no backing issues; needs `push` or
     a scope trim.
   - `DRIFT + ORPHANED` — both.

Keep the whole report under 300 words.

## `push` mode

1. Run `status` first and show it to the caller.
2. For each orphaned scope bullet, propose a GitHub issue: title, body
   (one paragraph quoting the relevant prose from ROADMAP.md), milestone,
   labels (infer from the surrounding milestone: `simulator`,
   `frontend`, `feature`, etc. — err on the side of fewer labels).
3. **Present the full list to the caller and ask for explicit approval
   before creating anything.** Creating GitHub issues is visible to
   others; it falls under the "risky action" bucket from the root
   guidelines.
4. On approval, create issues with:
   ```bash
   gh issue create --title "<title>" --body "<body>" \
       --milestone "<milestone title>" --label "<labels>"
   ```
5. Print the URLs of created issues.

## What the skill must not do

- **Never edit `docs/ROADMAP.md`.** The doc holds prose, and prose is the
  caller's to change. Report what is stale and stop.
- **Never add a list of open issues to the doc.** Live progress lives on
  GitHub.
- **Never close, reopen, rename, or relabel GitHub issues.** This skill
  only creates issues, and only in `push` mode with explicit approval.
- **Never force-push, rebase, or otherwise rewrite git history.** This
  skill writes nothing to the working tree.
- **Never fabricate an issue number.** The number comes from `gh issue
  create` output.
- **Never silently move an issue between milestones.** Moving an issue
  is a human decision; if `status` suggests an issue belongs elsewhere,
  flag it and stop.

## References

- `docs/ROADMAP.md` — the file this skill checks.
- The `ricky-groenewald/py6502` GitHub repo — the source of truth.
- Root `CLAUDE.md` §Workflow and `docs/ROADMAP.md` §Git workflow for the
  PR and review gates any roadmap change should eventually pass
  through.
