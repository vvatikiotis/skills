# Software engineering workflows

The skills split the work into three moves: **decide** what the system should
do, **implement** it test-first, and **ship** it as a pull request. You take the
behaviour decisions. The agent takes the code decisions and writes them down.

To see which skills each workflow starts, download
[workflows.html](workflows.html) and open it in a browser.

## Install them in each project

Each project that uses the Software Engineering skills gets its own copy. From
the project's folder:

```sh
npx skills add vvatikiotis/skills
```

It shows the skills by group and asks which ones you want, for which agents
and in which scope. Choose all of the Software Engineering group: these skills
call each other. The group holds 30 skills: the 29 Software Engineering skills
plus `writing-for-agents`, which `/retro` calls.

The copies do not change on their own. `npx skills update` gets the newest
published version, but it does not install new skills. Install those too:
[how](../../README.md#install-the-new-skills-after-an-update).

More commands: [the main README](../../README.md#installing).

## The building blocks

Every workflow is built from the same 13 skills: the Software Engineering
skills that other skills call. Learn them first: a workflow is then a sequence
of blocks you already know. Each area belongs to one move: Think and Spec to
decide, Implement and Review to implement, Ship to ship.

| Area | Building block | What it does | Used by |
|---|---|---|---|
| Think | grilling | Asks you questions in rounds, each with a recommended answer | grill-with-docs, wayfinder, triage, improve-codebase-architecture |
| Think | domain-modeling | Writes `GLOSSARY.md` terms and ADRs, only in a grilling session | grill-with-docs, wayfinder, triage, improve-codebase-architecture |
| Think | research | Collects facts from primary sources into a cited file | wayfinder |
| Think | prototype | Builds a throwaway trial to answer one design question | wayfinder |
| Spec | behavior-specification | Writes the `.feature` scenarios (Change mode); changes a meaning only with your OK. Also checks them (Review mode), only when you ask | grill-with-docs, wayfinder, triage, tdd |
| Spec | commit-decisions | Asks "Commit these to main and push?" for the scenarios, terms, ADRs and rejected requests of a session, and does it on your yes | grill-with-docs, wayfinder, triage, improve-codebase-architecture, behavior-specification |
| Implement | tdd | Makes each scenario fail, then builds the code under it test-first | implement, implement-spec, diagnosing-bugs, full-stop, full-send, babysit-pr, takeover, modernize, prototype |
| Implement | codebase-design | Gives the module design rules and the evidence test for boundary changes | tdd, codebase-overview, improve-codebase-architecture |
| Review | review-standards-spec | Checks a diff against the standards and the scenarios | implement, implement-spec, full-stop, full-send |
| Ship | file-pr | Opens or updates the PR and writes its body | implement-spec, full-stop, full-send, takeover, commit-decisions |
| Ship | babysit-pr | Watches checks and review bots until the PR is ready | implement-spec, full-stop, full-send, file-pr, takeover |
| Ship | leaving-pr-comments | Formats every comment and issue the agent posts | 10 skills that post to the tracker or a PR |
| Ship | modernize | Rebases an old PR and judges if it should still exist | takeover |

Two blocks carry most of the weight:

- **`tdd`:** every skill that builds or fixes behaviour sends its code through
  it, so the change starts with a failing scenario or test. Only mechanical
  fixes (lint, types, format) and rebase conflicts skip it.
- **`behavior-specification`:** every path that records behaviour goes through
  it. So the scenarios in `features/` stay the one spec.

You can also start most blocks yourself with a phrase, for example "grill me"
or "file a PR". The list is in [skills.md](skills.md).

## The main path

```mermaid
flowchart LR
  A["/setup-repo<br/>(once per repo)"] --> B["/grill-with-docs"] --> C["/to-tickets"] --> D["/implement #12"] --> E["full stop"] --> F["you merge"]
  C -- "several tickets" --> G["/implement-spec"] --> F
```

You type each step. The agent does the rest of it and stops.

| Step | You get | It stops at |
|---|---|---|
| `/setup-repo` | tracker notes, the `AGENTS.md` block, `GLOSSARY.md`, `docs/adr/`, `CODING_STANDARDS.md`, `IMPLEMENTATION_STANDARDS.md`, `features/`, a BDD runner in CI | a configured repo |
| `/grill-with-docs` | scenarios in `features/`, glossary terms, ADRs, committed to `main` on your yes | the end of the interview |
| `/to-tickets` | tickets on the tracker, each listing its scenario IDs | published tickets, or before that when a scenario is not on `main` on GitHub |
| `/implement #12` | step definitions, code and tests, reviewed | local commits on a branch, no push |
| or `/implement-spec` | for a feature with several tickets: all tickets built in parallel, one review of the whole branch, one PR (skip "full stop") | ready to merge |
| "full stop" | a PR with Decisions and Verification sections, CI green, bot reviews handled | ready to merge |

The scenarios in `features/` are the spec, and CI runs them. A scenario tagged
`@approved` is agreed but not built yet. A scenario tagged `@proposed` is not
agreed yet: the agent asks you before it builds it.

Scenarios, glossary terms and ADRs are decisions, valid before any code
exists, so they go to `main` first. At the end of an interview session that wrote some,
the agent lists them and asks "Commit these to main and push?". It asks every
time. When `main` is protected, it opens a small PR instead. If you say no,
the files stay uncommitted. `/to-tickets` stops until its scenarios are on
`main`, so merge that PR first. `/triage` asks only for glossary terms, ADRs
and the rejected requests in `.out-of-scope/`: its scenarios travel in the
agent brief. A scenario that `tdd` adds for a bug or a small task ships with its
code, so the agent does not ask.

After a session in a worktree or on another branch, run `git pull` in your
other checkouts of `main` before you build there.

## Who decides

| Decision | Who | Recorded in |
|---|---|---|
| Behaviour a user can see | you | scenarios in `features/` |
| Hard to reverse, surprising without context, and a real trade-off (ADR-level) | you, in a grilling session | `docs/adr/` |
| Domain terms | you, in a grilling session | `GLOSSARY.md` |
| Code, when nothing a user sees changes and it is not ADR-level: structure, libraries, data model, names, tests | the agent | commit messages, then the PR body |

This is why the agent stops mid-workflow:

- **Behaviour no scenario covers:** it asks you. If your own words already
  state the behaviour (your message, your PR comment, a ticket or bug report
  you wrote or triaged), it writes the scenario itself, unless an existing
  scenario says otherwise.
- **Your words contradict a scenario:** it shows you the old scenario and
  your new words, and asks. A task never changes an existing scenario on its
  own.
- **An ADR-level choice:** it stops and tells you the choice needs a
  `/grill-with-docs` session.
- **A conflict with an ADR, or a guardrail that blocks the work:** it stops
  and asks. The guardrails are the skills, `AGENTS.md`, the ADRs,
  `GLOSSARY.md`, `IMPLEMENTATION_STANDARDS.md` and the scenarios.
- **A new domain term:** it does not stop. It goes on with a working name,
  marked as a proposed term in the commit message and the PR, until you
  decide it in a grilling session.
- **An interview session wrote scenarios, terms, ADRs or rejected requests:** it lists them and asks
  "Commit these to main and push?", every time.
- **A changed interface between modules:** a code choice, but it needs
  evidence first (`codebase-design`).

## Where to put a project instruction

For example "use library X". Where it goes decides when the agent sees it.

| The instruction | Put it in | When the agent sees it |
|---|---|---|
| A large choice, hard to reverse: a framework, an ORM, a state or test library | an ADR in `docs/adr/`, from a `/grill-with-docs` session | `tdd` reads the ADRs in the area it touches before it writes code, and stops on a conflict. The review reports code that goes against an ADR. |
| A small rule for the whole project, for example "date-fns, not moment" | `CODING_STANDARDS.md` | Only at review. The implementer may first do it another way; the review then makes it fix that. |
| A small rule the implementer must know before it writes code, because a late fix is expensive | `IMPLEMENTATION_STANDARDS.md` | Before it writes code: `tdd` reads it, and the review checks it. 30 lines or fewer, because every implementer reads all of it. |
| A rule every agent needs, not only the implementer | one line in `AGENTS.md` | Always: every agent loads `AGENTS.md`. Keep it to a few lines, because every session pays for them. |
| Only for one task | your message, or the ticket | When that task runs. |

Give an ADR a title that names the area, for example "Use Drizzle for database
access", so that `tdd` finds it when it works there.

## Other workflows

The groups are the ones on the left of [the workflows map](workflows.html),
and [skills.md](skills.md#which-skill-calls-which) uses them too. They sort
workflows by what you start. The areas in [the building blocks table](#the-building-blocks)
sort the building blocks by move, so a block can have an area different from
its group: `modernize` is in the Ship area, but in the Continue group.

| Group | When you want to | Type | It ends with |
|---|---|---|---|
| Decide | Decide a feature, without building it yet | `/grill-with-docs`, then `/to-tickets` | tickets ready for `/implement` or `/implement-spec` |
| Decide | Plan work bigger than one session | `/wayfinder` | decision tickets, resolved one by one, until nothing is left to decide |
| Decide | Sort incoming issues | `/triage` | labelled issues; agent-ready ones list their scenarios |
| Decide | Check that the scenarios still match the code, the tests, `GLOSSARY.md` and the ADRs | `/behavior-specification review` | a list of problems and questions for you; nothing is written |
| Implement | Build all tickets of a feature at once | `/implement-spec` | one PR, ready to merge |
| Ship | Ship a change you already have | "full stop", or "full send" to also merge | a PR ready to merge, or merged |
| Ship | Open a PR only | "file a PR" | an open PR |
| Ship | Get a PR to green | "babysit" | CI green, bot reviews handled |
| Fix | Fix a bug | "diagnose", or describe the bug | a fix whose test failed first; then "full stop" ships it |
| Continue | Continue old work | "catch up", "take over" or "modernize" | the work resumed, finished or dropped |
| Architecture | Understand a codebase | `/codebase-overview` | a map of modules, flows and risky areas |
| Architecture | Improve its architecture | `/improve-codebase-architecture` | a report of candidates, then a grilling session on one |

## Watching a PR in a long session

In a long session, a fresh agent watches the PR, not the session that built
it. In T3 Code, that agent runs in a new thread: you get its link, and it asks
you its questions there.

[`babysit-pr`](../../babysit-pr/SKILL.md) needs no setup: it watches the
CI checks and review bots the repo already has. Waiting costs no tokens. A
watcher checks GitHub, and the agent wakes only when a check finishes, a
comment arrives or the base branch moves. Outside T3 Code, the watcher is
[`pr-wait`](../../babysit-pr/scripts/pr-wait), which needs `gh` logged in
and works only with GitHub.

## How a skill starts

- **`/name`**: only when you type it. The agent never starts it on its own.
- **A phrase**: when you say it, for example "full stop". Other skills can
  start it too.
- **On its own**: the agent starts it when the work fits, for example `tdd`
  whenever code is written.
- **Only from another skill**: `commit-decisions`.

The lists, and which skill calls which: [skills.md](skills.md).

