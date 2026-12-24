---
name: babysit-pr
description: "Trigger this if the user says 'babysit', or asks to watch or monitor a PR."
---

# Babysit PR

## Long session: hand the watching off

Each wake-up re-reads the whole session. In a long session, that makes every
wake-up expensive. Decide before you start to watch:

- **Long session:** this session wrote, fixed or reviewed the code of this PR,
  or it read many files or ran many tests. Do not watch here: hand the
  watching to a fresh agent.
- **Short session:** this session started only to file or watch this PR.
  Watch here (see Waiting).

To hand off:

1. Handle the current checks and comments first. If this session watches the
   PR, unwatch it.
2. Write a short brief. Give pointers, not copies:
   - the first line `babysit <PR URL>`, then "This session is short: watch
     here, do not hand off.";
   - the branch and the path of the checkout;
   - whether the user asked to merge. The fresh agent merges only then;
   - in your own words, the steps of the calling skill that come after
     babysitting, for example its final readiness check, the merge or the
     report.
3. Start the fresh agent, and do not change the checkout after that:
   - **In T3 Code:** start a new thread with `t3_thread_launch`, bound to this
     checkout (`workspaceStrategy` type `existing_worktree`, `worktreePath`
     this checkout). Give the user the thread's link and end your turn. The
     new thread does the remaining steps and asks the user its own questions.
   - **Outside T3 Code:** start a subagent with a fresh context window, in the
     foreground. It does the remaining steps. Relay its report. If it returns
     a question for the user, ask the user, then give the answer to a new
     fresh subagent together with the brief.

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question.
- **Outside T3 Code:** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input).

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
- Handle each real finding by its kind:
  - Mechanical (lint, types, format, flaky test): fix it directly.
  - A real bug: call the Skill tool with "tdd" for the fix.
  - A finding that asks for a behaviour change: stop and ask the user. A PR
    comment from the user is the user's own words, so it states the
    behaviour: go on through `tdd`, unless it contradicts an existing
    scenario.
  - A PR comment that confirms or adds a glossary term or an ADR: write
    nothing, warn the user ("Glossary terms and ADRs are decided only in a
    grilling session. Run /grill-with-docs."), and stop.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread (`leaving-pr-comments`).
- Keep the PR small: prove each fix and prefer deleting or narrowing code.
  Keep the tests that `tdd` wrote and the scenarios in `features/`: they are
  part of the change. Delete only repro scripts and tests you wrote only for
  the proof, unless they clear the repo's testing bar. If review fixes start
  growing the PR meaningfully, stop immediately and check with the user.
- Scenarios in `features/` are the spec, not tests to trim. Never delete or
  narrow a scenario to keep the PR small or to make a check pass. When a check
  fails on a scenario, fix the code; if the scenario itself looks wrong, stop
  and ask the user.
- After each push whose commits record new decisions, add them to the
  "Decisions" section of the PR body. Do not call `file-pr`: it can continue
  into `babysit-pr`, and a call back could loop.

## Base branch and merge

- Run `git fetch` and check `main` before calling the PR ready or merging
  (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if `BEHIND`,
  `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
