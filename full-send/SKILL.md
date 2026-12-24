---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Complete the task end-to-end unattended, from current state to a merged PR.
Only assume this autonomy when the user explicitly says "full send".

## Permissions granted

- Merge the PR once the merge gate passes.
- Force-push this task's branch with `--force-with-lease` after a rebase.
- Run whatever direct proof or tests the change needs without asking first
  (including browser, simulator/device, app, or dev-server checks). This
  overrides ask-first test rules, not repo rules on *how* to test or what
  permanent CI tests to keep.

## Steps

1. **Finish the change:** Create a branch if on the default branch. Make the
   smallest change that solves the goal. When code is still to be written,
   call the Skill tool with "tdd" for it.
2. **Prove it:** Verify every change directly (repro before/after, repo checks,
   or running the app for UI/runtime work). Keep the tests that tdd wrote and
   the scenarios in `features/`: they are part of the change. Delete only repro
   scripts and tests you wrote only for this proof, unless they clear the
   repo's testing bar.
3. **Review:** Find the newest commit on this branch with the trailer
   `Reviewed: review-standards-spec` (`/implement` and `/implement-spec` add it):

   ```sh
   git log -1 --format=%H --grep='^Reviewed: review-standards-spec$' \
     "$(git merge-base HEAD origin/<default-branch>)"..HEAD
   ```

   No commits after it: skip the review. Otherwise call the Skill tool with
   "review-standards-spec" on the commits after it; with no such commit, on
   all commits since the merge-base with the default branch. Handle its
   findings:
   - (b) behaviour in the diff that no scenario asked for, and (f) behaviour
     changes with no scenario: these are behaviour decisions. Stop and ask the
     user.
   - (d) a design choice that is ADR-level: stop and tell the user: "This is
     an ADR-level decision. It needs a /grill-with-docs session."
   - Fix the other findings, and prove the fixes.
4. **Open the PR:** Rebase onto the latest default branch and open a real PR
   (not a draft). Call the Skill tool with "file-pr" for the title and
   description. Attach screenshots when they help and you have a way to
   upload them.
5. **Babysit to green:** Once the PR is filed, use `babysit-pr`
   (`watch_pull_request` in T3 Code) to stay active through CI and review bots.
   Prove any fixes before pushing.
6. **Merge:** When the merge gate passes, merge via the repo's normal method
   (never `--admin`). If a merge queue or auto-merge is used, wait until GitHub
   shows the PR as merged.
7. **Report:** Share the PR link, merge commit, proof, and decisions made.

## Scenarios

In a repo with `features/`:

- Every behaviour change needs a passing scenario. When the project has no
  feature runner, an `@approved` scenario is enough: put the no-runner message
  in Verification. `tdd` writes the scenarios; do not call
  `behavior-specification` directly.
- List the scenario IDs in Verification.
- Never delete a scenario.

## Merge gate

All true on the latest commit:

- Proof covers every change in the diff.
- In a repo with `features/`, every behaviour change has its scenario
  (see Scenarios).
- Required checks are green and review bots finished (each finding fixed or
  dismissed with a reason; ignore bot "needs human review" stamps if confident).
- No human review still requests changes.
- Branch is up to date with the default branch and mergeable (`BEHIND` or
  `DIRTY` means rebase and re-verify).

## Asking the user

If blocked (cannot prove the change, a review stop in step 3, merge gate
cannot pass, ambiguous goal, obsolete PR, or out-of-scope action like
prod/data deletion), stop watching the PR and use the harness question tool
with the PR link, blocker, and options (recommendation first). Decide everything else yourself and list those calls in
the final report.
