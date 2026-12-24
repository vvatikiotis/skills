---
name: full-stop
description: Trigger this if the user says 'full stop', even as a closing "Full stop." that reads like emphasis.
---

# Full Stop

Complete the task end-to-end until the PR is ready for the user to merge. Never
merge it.

## Permissions and guardrails

- You may commit, push, rebase, and `--force-with-lease` on this task's branch.
- You may run direct proof and tests without asking first (browser, device,
  app, dev server), overriding ask-first test rules.
- **Never merge**, enable auto-merge, enter a merge queue, push to the default
  branch, or delegate merging. Disable existing auto-merge and remove the PR
  from any merge queue before starting and before each push.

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
5. **Babysit to ready:** Once the PR is filed, use `babysit-pr`
   (`watch_pull_request` in T3 Code) to monitor CI and review bots. Prove any
   fixes before pushing.
6. **Stop at the gate:** Confirm on live GitHub that the PR is open, up to date
   with the base branch, mergeable, not draft/`WIP:`, auto-merge is off,
   required checks are green, review bots/human requests are resolved, and, in
   a repo with `features/`, every behaviour change has its scenario (see
   Scenarios). Stop watching and hand off.

## Scenarios

In a repo with `features/`:

- Every behaviour change needs a passing scenario. When the project has no
  feature runner, an `@approved` scenario is enough: put the no-runner message
  in Verification. `tdd` writes the scenarios; do not call
  `behavior-specification` directly.
- List the scenario IDs in Verification.
- Never delete a scenario.

## WIP on pushback

If the PR is open and the user pushes back in any way (disagrees, asks for
changes, or questions the diff), mark it WIP immediately before investigating or
editing:

1. Convert to draft (`gh pr ready --undo`) and prefix the title with `WIP:`.
2. Confirm auto-merge is off and not in a merge queue. (If already merged or
   closed, stop and report immediately.)
3. Keep draft + `WIP:` while iterating or if handing back unresolved. Once
   resolved and pushed, remove `WIP:` and mark ready (`gh pr ready`) so CI and
   bots run before stopping at the gate.

## Handoff and blockers

Report: PR link, head SHA, readiness state (ready / waiting on human approval /
blocked), proof, review outcome, risks, and explicit confirmation that the PR
is open, unmerged, and whether it is draft/WIP. If blocked (cannot prove, a
review stop in step 3, ambiguous goal, obsolete PR, or out-of-scope action),
stop watching and ask the user with the question tool (recommendation first).
