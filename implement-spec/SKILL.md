---
name: implement-spec
description: "Trigger this if the user says '/implement-spec'. Builds all tickets of a spec on one integration branch, and ends with one PR that is ready to merge."
disable-model-invocation: true
---

You have been given a spec: the scenarios in `features/`, plus the tickets from /to-tickets. Each ticket lists the IDs of the scenarios it makes pass.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-repo`.

The goal is the entire spec implemented on a single **integration branch**, ending in one PR for all tickets that is ready to merge and closes every ticket.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window. The one exception is the merge in step 5: do it yourself.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. Open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the tickets. Keep it a draft while the tickets are built.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - merges the integration branch tip into its own branch before reporting done.

   When `tdd` stops (a question for the user, or an ADR-level choice), the subagent does not finish its ticket: it returns the question to you. Tickets that depend on a stopped ticket wait. The other tickets go on.

5. Once an **implementer subagent** completes, merge its branch into the integration branch yourself:

   ```sh
   git merge --no-ff <ticket-branch>
   ```

   The implementer merged the integration branch tip before it reported, so this merge is usually clean. On a conflict, run `git merge --abort`. Send the ticket back to its implementer subagent, or to a fresh one if it has ended, to merge the new integration branch tip and resolve the conflict. Then merge again.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. When the frontier is empty and tickets are stopped, ask the user all collected questions at once. List each ADR-level stop with them, and tell the user: "This is an ADR-level decision. It needs a /grill-with-docs session." Then finish the stopped tickets with fresh **implementer subagents**. A ticket with an ADR-level stop, the tickets that depend on it, the review and the PR wait until the user says the session is done.

8. Once all tickets are complete, call the Skill tool with `review-standards-spec` on the integration branch, from its merge-base with the default branch. Handle its findings:
   - (b) behaviour in the diff that no scenario asked for, and (f) behaviour changes with no scenario: these are behaviour decisions. Stop and ask the user.
   - (d) a design choice that is ADR-level: stop and tell the user: "This is an ADR-level decision. It needs a /grill-with-docs session."
   - Fix the other findings in a single fresh **implementer subagent**.

   Then mark the review with an empty commit on the integration branch, also when the review found nothing to fix. A later "full stop" or "full send" then reviews only the commits after it. Do not amend: the branch is already pushed.

   ```sh
   git commit --allow-empty -m "Review marker (empty commit, no code changes)" \
     -m "Reviewed: review-standards-spec"
   ```

9. Clean up all **implementer subagent** worktrees.

10. Call the Skill tool with `file-pr` to write the PR body (it updates the draft PR and keeps its closing references). Mark the PR ready for review. Post the code review's reports on it with the `leaving-pr-comments` skill. Then call the Skill tool with `babysit-pr`.

## Where this stops

Stop when the PR is ready to merge. Never merge it. Report the PR.
