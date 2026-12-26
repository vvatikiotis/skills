# Skills reference

## How a skill starts

**Explicit** means the skill runs only when you type `/name`. The agent never
starts it on its own, and no other skill calls it. These skills start long or
costly work (an interview, published tickets, parallel builds), so you choose
when. Technically, an explicit skill sets both flags:
`disable-model-invocation: true` in `SKILL.md` for Claude Code, and
`allow_implicit_invocation: false` in `agents/openai.yaml` for Codex.

Every other skill can start in two ways: when you say its **phrase**, or when
another skill **calls it** ([which skill calls which](#which-skill-calls-which)).
One skill, `commit-decisions`, starts only when another skill calls it.
A few also start **on their own** when the work fits.

### Software Engineering skills

**Explicit (11):** `/setup-repo`, `/grill-with-docs`, `/to-tickets`,
`/wayfinder`, `/triage`, `/implement`, `/implement-spec`,
`/codebase-overview`, `/improve-codebase-architecture`, `/retro`, `/wizard`.

**Started by a phrase (13):**

| Say | Skill |
|---|---|
| "full stop" | [`full-stop`](../../full-stop/SKILL.md) |
| "full send" | [`full-send`](../../full-send/SKILL.md) |
| "file a PR" | [`file-pr`](../../file-pr/SKILL.md) |
| "babysit" | [`babysit-pr`](../../babysit-pr/SKILL.md) |
| "take over", "takeover" | [`takeover`](../../takeover/SKILL.md) |
| "modernize", "rebase this PR" | [`modernize`](../../modernize/SKILL.md) |
| "catch up", "catch me up" | [`catch-up`](../../catch-up/SKILL.md) |
| "review standards", "review spec" | [`review-standards-spec`](../../review-standards-spec/SKILL.md) |
| "behavior spec", "feature file", "Given/When/Then", "migrate SPEC.md" | [`behavior-specification`](../../behavior-specification/SKILL.md) |
| "grill", "grill me" | [`grilling`](../../grilling/SKILL.md) |
| "research" | [`research`](../../research/SKILL.md) |
| "prototype" | [`prototype`](../../prototype/SKILL.md) |
| "deep module" | [`codebase-design`](../../codebase-design/SKILL.md) |

Two of these check the spec, and they do different jobs:

- **"review spec"** starts `review-standards-spec`. It checks a code diff
  against the scenarios and the coding standards.
- **`/behavior-specification review`** checks the scenarios themselves against
  the code, the tests, `GLOSSARY.md` and the ADRs. It writes nothing. No other
  skill starts it: the skills that call `behavior-specification` use its other
  mode, Change, which writes scenarios.

**Started on their own (4):** [`tdd`](../../tdd/SKILL.md) (code is being written), [`diagnosing-bugs`](../../diagnosing-bugs/SKILL.md)
(something is broken; also "diagnose"), [`domain-modeling`](../../domain-modeling/SKILL.md) (`GLOSSARY.md` or
an ADR is written; it writes only inside a grilling session),
[`leaving-pr-comments`](../../leaving-pr-comments/SKILL.md) (any comment or issue the agent posts).

**Started only by another skill (1):** [`commit-decisions`](../../commit-decisions/SKILL.md) (a session wrote
scenarios, glossary terms, ADRs or rejected requests).

### General skills

**Explicit (1):** `/wait-what`.

**Phrase (1):** [`lavish-artifacts`](../../lavish-artifacts/SKILL.md) ("lavish").

**On their own (1):** [`writing-for-agents`](../../writing-for-agents/SKILL.md) (editing a skill or `AGENTS.md`).

## Which skill calls which

A call means one skill loads another. A `/name` in a skill's text only points
you to it, so it is not a call.

### Software Engineering skills

The groups are the ones on the left of [the workflows map](workflows.html).
A building block that calls other skills is listed in the group of the
skills that use it, for example [`modernize`](../../modernize/SKILL.md) under Continue.

**Decide**

| Skill | Calls |
|---|---|
| [grill-with-docs](../../grill-with-docs/SKILL.md) | [grilling](../../grilling/SKILL.md), [domain-modeling](../../domain-modeling/SKILL.md), [behavior-specification](../../behavior-specification/SKILL.md), [commit-decisions](../../commit-decisions/SKILL.md) |
| [wayfinder](../../wayfinder/SKILL.md) | [grilling](../../grilling/SKILL.md), [domain-modeling](../../domain-modeling/SKILL.md), [behavior-specification](../../behavior-specification/SKILL.md), [commit-decisions](../../commit-decisions/SKILL.md), [research](../../research/SKILL.md), [prototype](../../prototype/SKILL.md), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [triage](../../triage/SKILL.md) | [grilling](../../grilling/SKILL.md), [domain-modeling](../../domain-modeling/SKILL.md), [behavior-specification](../../behavior-specification/SKILL.md), [commit-decisions](../../commit-decisions/SKILL.md) (for terms, ADRs and rejected requests), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [to-tickets](../../to-tickets/SKILL.md) | [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [prototype](../../prototype/SKILL.md) | [tdd](../../tdd/SKILL.md) and [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) (after you approve a prototype) |
| [behavior-specification](../../behavior-specification/SKILL.md) | [commit-decisions](../../commit-decisions/SKILL.md) (when you start it directly) |
| [commit-decisions](../../commit-decisions/SKILL.md) | [file-pr](../../file-pr/SKILL.md) (when `main` is protected) |

**Implement**

| Skill | Calls |
|---|---|
| [implement](../../implement/SKILL.md) | [tdd](../../tdd/SKILL.md), [review-standards-spec](../../review-standards-spec/SKILL.md) |
| [implement-spec](../../implement-spec/SKILL.md) | [tdd](../../tdd/SKILL.md) (one subagent per ticket), [review-standards-spec](../../review-standards-spec/SKILL.md), [file-pr](../../file-pr/SKILL.md), [babysit-pr](../../babysit-pr/SKILL.md), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [tdd](../../tdd/SKILL.md) | [behavior-specification](../../behavior-specification/SKILL.md), [codebase-design](../../codebase-design/SKILL.md) |

**Ship**

| Skill | Calls |
|---|---|
| [full-stop](../../full-stop/SKILL.md) | [tdd](../../tdd/SKILL.md), [review-standards-spec](../../review-standards-spec/SKILL.md), [file-pr](../../file-pr/SKILL.md), [babysit-pr](../../babysit-pr/SKILL.md) |
| [full-send](../../full-send/SKILL.md) | [tdd](../../tdd/SKILL.md), [review-standards-spec](../../review-standards-spec/SKILL.md), [file-pr](../../file-pr/SKILL.md), [babysit-pr](../../babysit-pr/SKILL.md) |
| [file-pr](../../file-pr/SKILL.md) | [babysit-pr](../../babysit-pr/SKILL.md) (when you ask), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [babysit-pr](../../babysit-pr/SKILL.md) | [tdd](../../tdd/SKILL.md), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |

**Fix**

| Skill | Calls |
|---|---|
| [diagnosing-bugs](../../diagnosing-bugs/SKILL.md) | [tdd](../../tdd/SKILL.md) |

**Continue**

| Skill | Calls |
|---|---|
| [takeover](../../takeover/SKILL.md) | [modernize](../../modernize/SKILL.md), [tdd](../../tdd/SKILL.md), [file-pr](../../file-pr/SKILL.md), [babysit-pr](../../babysit-pr/SKILL.md), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [modernize](../../modernize/SKILL.md) | [tdd](../../tdd/SKILL.md) (for rework only), [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |
| [catch-up](../../catch-up/SKILL.md) | [leaving-pr-comments](../../leaving-pr-comments/SKILL.md) |

**Architecture**

| Skill | Calls |
|---|---|
| [codebase-overview](../../codebase-overview/SKILL.md) | [codebase-design](../../codebase-design/SKILL.md) |
| [improve-codebase-architecture](../../improve-codebase-architecture/SKILL.md) | [codebase-design](../../codebase-design/SKILL.md), [grilling](../../grilling/SKILL.md), [domain-modeling](../../domain-modeling/SKILL.md), [commit-decisions](../../commit-decisions/SKILL.md) |

**Standalone**

| Skill | Calls |
|---|---|
| [retro](../../retro/SKILL.md) | [writing-for-agents](../../writing-for-agents/SKILL.md) |

These call no other skill: [`setup-repo`](../../setup-repo/SKILL.md), [`review-standards-spec`](../../review-standards-spec/SKILL.md),
[`grilling`](../../grilling/SKILL.md), [`domain-modeling`](../../domain-modeling/SKILL.md), [`codebase-design`](../../codebase-design/SKILL.md),
[`leaving-pr-comments`](../../leaving-pr-comments/SKILL.md), [`research`](../../research/SKILL.md), [`wizard`](../../wizard/SKILL.md).

The Software Engineering skills that other skills call are the building
blocks. Their areas, and who uses each one, are in [the building blocks table](README.md#the-building-blocks).
[`leaving-pr-comments`](../../leaving-pr-comments/SKILL.md) is used by [wayfinder](../../wayfinder/SKILL.md), [triage](../../triage/SKILL.md), [to-tickets](../../to-tickets/SKILL.md),
[implement-spec](../../implement-spec/SKILL.md), [file-pr](../../file-pr/SKILL.md), [babysit-pr](../../babysit-pr/SKILL.md), [takeover](../../takeover/SKILL.md), [modernize](../../modernize/SKILL.md), [catch-up](../../catch-up/SKILL.md) and
[prototype](../../prototype/SKILL.md).

### General skills

[`lavish-artifacts`](../../lavish-artifacts/SKILL.md), [`wait-what`](../../wait-what/SKILL.md) and
[`writing-for-agents`](../../writing-for-agents/SKILL.md) call no other skill.
