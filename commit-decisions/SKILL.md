---
name: commit-decisions
description: "Use only when another skill calls it. Asks the user whether to commit the decisions of this session (scenarios, GLOSSARY.md terms, ADRs, .out-of-scope/ files) to main, and does it on yes."
---

# Commit Decisions

Scenarios, glossary terms, ADRs and the rejected requests in `.out-of-scope/` are decisions. They are valid before any code exists, so they belong on `main`. Here `main` means the repo's default branch.

## Ask

If the session wrote none of the files the calling skill names, stop here and ask nothing.

List what this session wrote: the scenario IDs with their tags, the glossary terms, the ADRs, and the `.out-of-scope/` files. Then ask:

> Commit these to main and push?

Always ask, and wait for the answer. An earlier yes or a general permission to commit does not replace it.

- **No:** leave the files uncommitted. Tell the user which files these are, and that `/to-tickets` stops until their scenarios are on `main`.
- **Yes:** go on.

## Commit

Commit only the listed files. Run `git fetch` first. Stop and ask the user when one of these files also has changes this session did not make: older uncommitted edits, or commits on this branch that are not on `main`.

**On `main`:**

1. If `main` has unpushed commits, show them and ask: the push would publish them too.
2. If `main` is behind, run `git pull --ff-only`.
3. Commit the files and push.

**On another branch or in a worktree:**

1. Commit the files on the current branch.
2. Make a temporary worktree at `origin/main`, cherry-pick that commit there, and push it to `main`. Remove the worktree.
3. Merge `origin/main` into the current branch. Do not push the current branch.
4. Tell the user to run `git pull` in each other checkout of `main` before they build there: it does not have these files yet.

**When `main` is protected:** push the commit on a new branch from `origin/main`. Call the Skill tool with "file-pr" to open a small PR with only these files. If the session ran on `main`, then run `git reset --keep origin/main`: the files are in the PR and come back when it merges. Tell the user that `/to-tickets` stops until the PR is merged.

On a conflict or a failed step, abort that step, keep the files, and tell the user. Never force-push.

**Done when:** the files are on `main` on the remote, or in an open PR, and you told the user which.
