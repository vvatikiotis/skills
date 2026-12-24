---
name: implement
description: "Trigger this if the user says '/implement'. Builds one ticket or piece of work as local commits on a branch, and opens no PR."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Before you change anything, check the current branch. If it is the repo's default branch (usually `main`), create a new branch named for the work and switch to it.

Call the Skill tool with "tdd" for all the code you write.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to that branch. Never commit to the default branch.

Then call the Skill tool with "review-standards-spec" to review all commits made in this session. Handle its findings:

- (b) behaviour in the diff that no scenario asked for, and (f) behaviour changes with no scenario: these are behaviour decisions. Stop and ask the user.
- (d) a design choice that is ADR-level: stop and tell the user: "This is an ADR-level decision. It needs a /grill-with-docs session."
- Fix the other findings. Commit the fixes on top.

After the review fixes, add the trailer `Reviewed: review-standards-spec` to the last commit's message (`git commit --amend`; implement never pushes, so this is safe). Add it also when the review found nothing to fix. Later skills review only the commits after it.

## Where this stops

Stop after the review fixes are committed. Do not push and do not open a PR.
Report the branch and the commits. Then tell the user the next steps:

- Keep it local: nothing more to do. Use this for a trial, to read the code first, or in a repo without a remote.
- Take it to a PR that is ready to merge: say "full stop".
- Open a PR only: say "file a PR".
