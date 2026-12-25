# Skills

Agent skills, in 2 groups.

## Using the skills (explore this first)

### Guides

- Which skills each workflow starts (download the file and open it in a browser): [docs/guide/workflows.html](docs/guide/workflows.html)
- How to use the Software Engineering skills: [docs/guide/](docs/guide/README.md)
- Each skill, how it starts and which skill calls which: [docs/guide/skills.md](docs/guide/skills.md)

### Installing

The skills are installed from the published repo,
[vvatikiotis/skills](https://github.com/vvatikiotis/skills), with the
[skills](https://github.com/vercel-labs/skills) package:

| | Command |
|---|---|
| Choose the skills, the agents and the scope with questions | `npx skills add vvatikiotis/skills` |
| List the skills, without installing | `npx skills add vvatikiotis/skills --list` |
| Install some skills by name | `npx skills add vvatikiotis/skills --skill tdd wait-what` |
| Update the installed skills | `npx skills update` |

- The skills are in two groups, `software-engineering` and `general`. A group
  also holds every skill its skills call.
- An install is a copy. It changes only when you run `npx skills update`.

### Install the new skills after an update

`npx skills update` does not install skills that are new in the published repo.
It only lists them. The skills call each other, so install a new skill when one
of your skills calls it. For example, five Software Engineering skills call
`commit-decisions`: without it, they cannot do their last step.

| | Command |
|---|---|
| Install one new skill | `npx skills add vvatikiotis/skills --skill commit-decisions` |
| Install every skill you do not have, also the ones you left out before | `npx skills update --discover` |

[Which skill calls which](docs/guide/skills.md#which-skill-calls-which) shows
what your skills need. If you use the whole Software Engineering group, install
each new skill of that group.

## Software Engineering

- [babysit-pr](babysit-pr/SKILL.md)
- [behavior-specification](behavior-specification/SKILL.md)
- [catch-up](catch-up/SKILL.md)
- [codebase-design](codebase-design/SKILL.md)
- [codebase-overview](codebase-overview/SKILL.md)
- [commit-decisions](commit-decisions/SKILL.md)
- [diagnosing-bugs](diagnosing-bugs/SKILL.md)
- [domain-modeling](domain-modeling/SKILL.md)
- [file-pr](file-pr/SKILL.md)
- [full-send](full-send/SKILL.md)
- [full-stop](full-stop/SKILL.md)
- [grill-with-docs](grill-with-docs/SKILL.md)
- [grilling](grilling/SKILL.md)
- [implement](implement/SKILL.md)
- [implement-spec](implement-spec/SKILL.md)
- [improve-codebase-architecture](improve-codebase-architecture/SKILL.md)
- [leaving-pr-comments](leaving-pr-comments/SKILL.md)
- [modernize](modernize/SKILL.md)
- [prototype](prototype/SKILL.md)
- [research](research/SKILL.md)
- [retro](retro/SKILL.md)
- [review-standards-spec](review-standards-spec/SKILL.md)
- [setup-repo](setup-repo/SKILL.md)
- [takeover](takeover/SKILL.md)
- [tdd](tdd/SKILL.md)
- [to-tickets](to-tickets/SKILL.md)
- [triage](triage/SKILL.md)
- [wayfinder](wayfinder/SKILL.md)
- [wizard](wizard/SKILL.md)
- [writing-for-agents](writing-for-agents/SKILL.md)

## General

- [lavish-artifacts](lavish-artifacts/SKILL.md)
- [wait-what](wait-what/SKILL.md)
- [writing-for-agents](writing-for-agents/SKILL.md)

## Report a problem

This repo is generated: every publish overwrites it. Please open an issue.
Pull requests are not merged here.

## Licence

MIT. Each skill's folder has the licence text of its source.
