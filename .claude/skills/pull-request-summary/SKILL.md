---
name: pull-request-summary
description: Writes a pull request description from local commits that are not yet pushed (or not yet in develop). Use when creating a PR, writing a PR description, or when the user asks to summarize changes for a pull request.
---

Write the PR description in the format of `.github/pull_request_template.md`. Read that file first so the output follows the current template.

## 1. Find the commits to describe

PRs target `develop`, and the commits may not be pushed yet, so never rely on a remote branch existing.

1. Pick the base, first match wins:
   - the user named a base or a commit count: use that;
   - `git rev-parse --abbrev-ref @{upstream}` succeeds: base is `@{upstream}` (only the unpushed commits);
   - otherwise base is `origin/develop`, falling back to local `develop`.
2. Run `git log --reverse --format='%h %s%n%b' <base>..HEAD` and `git diff <base>...HEAD --stat`, then `git diff <base>...HEAD` for the details.
3. If the range is empty, say so and stop. If it contains commits that look unrelated to each other, show the list and ask which ones belong in the PR.
4. Also check `git status`: uncommitted changes are not part of the PR. Mention them in one line if present.

## 2. Gather context

- Jira ticket: the repo standard is `EPMRPP-<number>` (commit subjects look like `EPMRPP-118643 || Title`). Look for it in commit messages and the branch name. Do not invent one.
- If no ticket is found, use a short meaningful name derived from the change (kebab-case, 2-4 words, e.g. `retries-race-fix`). Don't ask the user; just mention in the final reply that no ticket was found.
- Read the diff, not just commit subjects. Several commits often refine each other (fix-ups, reverts), so describe the net result, not the history.

## 3. Write the description

```
## Summary

<2-4 sentences: what changed and why. Mention the ticket: EPMRPP-<number> (omit if none)>

- <specific change, grouped by concern, brief>
- <mention deleted/renamed files and any behavior change visible to users>

## Checklist

- [x] / [ ] ...copied from the template
```

Rules:
- Lead with the user-visible effect (config option, `ReportingApi` method, bug fixed), not file names.
- Mark a checklist item `[x]` only when the diff proves it (e.g. specs in `src/__tests__/` changed, `README.md`/`CHANGELOG.md` touched). Lint/build/test: tick only if you ran them in this session and they passed; otherwise leave unticked.
- If a public change lacks a `README.md` or `CHANGELOG.md` update, or a behavior change lacks a spec, flag it to the user instead of ticking the box.
- Flag breaking changes explicitly with `**Breaking change**`, matching the changelog convention.
- Keep it short; no filler, no restating the diff line by line.

## 4. Deliver

Do not print the description in the chat. Save it for the user's review:

- File: `PR-<ticket-or-short-name>-summary.md` in the repository root, e.g. `PR-EPMRPP-118643-summary.md` or `PR-retries-race-fix-summary.md` (`PR-*-summary.md` is gitignored). Overwrite an existing file with the same name.
- Reply with only: the file path, the commit range used (base and number of commits), and any flags (missing ticket, missing README/CHANGELOG/spec, unticked checklist items, uncommitted changes). Keep it to a few lines.

Do not create the PR, push, or commit unless asked. If asked to create the PR with `gh pr create --base develop --body-file <file>`, end the body with the attribution line from the session instructions and prefix the title with `EPMRPP-<number> || ` when a ticket exists.
