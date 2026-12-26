---
name: setup-repo
description: "Trigger this if the user says '/setup-repo'. Sets up a repo for the engineering skills: the GitHub issue tracker, triage labels, the AGENTS.md block, GLOSSARY.md, docs/adr/, CODING_STANDARDS.md, IMPLEMENTATION_STANDARDS.md, features/ with a feature runner, and CI for the scenarios. Writes the files after the user accepts the drafts, and commits nothing."
disable-model-invocation: true
---

# Setup repo

Write the per-repo files that the engineering skills read. Explore first, show the drafts, and write only after the user accepts them. Run it again to update: edit the files this skill wrote before, do not add copies.

## 1. Explore

Read what exists. Do not assume.

- **Remote:** `git remote -v`. Only GitHub is supported for now. With no GitHub remote, get the repo URL from the user and add it (`git init` first if needed). For another host, stop and tell the user that only GitHub is supported for now. **Done when** `gh repo view` prints the repo from this directory.
- **Agent files:** `AGENTS.md` and `CLAUDE.md` at the root, and any `## Agent skills` block in them.
- **Earlier output:** `docs/agents/`.
- **Domain docs:** `GLOSSARY.md`, `GLOSSARY-MAP.md`, `docs/adr/`. When a legacy `CONTEXT.md` is a glossary of domain terms, offer to `git mv` it to `GLOSSARY.md`.
- **Coding standards:** `CODING_STANDARDS.md`, `IMPLEMENTATION_STANDARDS.md`, and coding rules in `CONTRIBUTING.md` or other docs.
- **Spec:** `features/`, step definitions, a feature runner, and each `SPEC.md` that states the project's behaviour (`git ls-files -co --exclude-standard SPEC.md '*/SPEC.md'`).
- **Tests:** the test framework (Vitest, pytest, or other) and the language.
- **CI:** `.github/workflows/`, and which workflow runs the tests on push and pull request.
- **Labels:** `gh label list`.

## 2. Ask

Ask one question at a time. Put the recommended answer first, so the user can accept it in a word. Skip a question when exploration settled it.

- **Triage labels:** "Do you want to keep the default triage labels? (recommended: yes)". On no, collect the label string for each role, so /triage applies the existing labels and does not make duplicates.
- **Runner:** choose it from the test framework without asking: QuickPickle for Vitest, pytest-bdd for pytest, otherwise the Cucumber implementation for the project's language. Ask only when the project has no test framework or more than one.

## 3. Show the drafts

Show the user a draft of each file you will write or change: the AGENTS.md block, `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, the stubs, the runner setup and the CI change. Let the user edit them. Write on the user's OK.

## 4. Write

### AGENTS.md block

Write the block in `AGENTS.md`. Create `AGENTS.md` when it is missing. When `CLAUDE.md` exists and does not import `AGENTS.md`, add the line `@AGENTS.md` at its top, so Claude Code reads the block too. When the block exists, update it in place. Do not change other sections.

```markdown
## Agent skills

### Issue tracker

GitHub Issues in <owner>/<repo>. See `docs/agents/issue-tracker.md`.

### Triage labels

<The default labels | Custom labels>. See `docs/agents/triage-labels.md`.

### Spec

The spec is the Gherkin scenarios in `features/`. Untagged scenarios must pass. `@approved` (agreed, not passing yet) and `@proposed` (not agreed yet) are skipped in CI.

- Run the scenarios as CI does: `<command>`
- Run one scenario by ID, skipped tags included: `<command>`

### Domain docs

Terms: `GLOSSARY.md`. Decisions: `docs/adr/`. Both are written only in a grilling session (/grill-with-docs).
```

### Tracker and labels

- Write `docs/agents/issue-tracker.md` from [issue-tracker-github.md](issue-tracker-github.md).
- Write `docs/agents/triage-labels.md` from [triage-labels.md](triage-labels.md), with the user's label strings.
- Create each label that `gh label list` does not show: `gh label create <label>`. That is the triage labels from the table, and the labels /wayfinder puts on its issues: `wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` and `wayfinder:task`. `gh issue create --label` fails when the label does not exist.

### Glossary and ADRs

- When neither `GLOSSARY.md` nor `GLOSSARY-MAP.md` exists, write this stub:

  ```markdown
  # <Project name>

  Domain terms for this project. Terms are added only in a grilling session (/grill-with-docs).

  ## Language
  ```

- When `docs/adr/` is missing, create it with an empty `docs/adr/.gitkeep`.

### Coding standards

When `CODING_STANDARDS.md` is missing, write this stub at the root. When `CONTRIBUTING.md` or another doc already holds coding rules, add a line under the intro that points to it; do not copy the rules.

```markdown
# Coding standards

How code in this project is written. The code review checks every diff against these rules, and /retro adds a rule when a session shows a repeated mistake. Leave out what a tool already enforces (formatter, linter, type checker).

A large choice that is hard to reverse (a framework, an ORM, a state or test library) is not a rule here: it is an ADR in `docs/adr/`, made in a /grill-with-docs session. A rule the implementer must know before it writes code goes in `IMPLEMENTATION_STANDARDS.md`.

## Rules
```

When `IMPLEMENTATION_STANDARDS.md` is missing, write this stub at the root:

```markdown
# Implementation standards

The few rules the agent that writes the code must know before it starts. `tdd` reads this file before it writes code, and the code review checks it. Keep it to 30 lines or fewer, because every implementer reads all of it.

A rule goes here only when a late fix is expensive (it shapes the design) or the review keeps sending it back. Other rules go in `CODING_STANDARDS.md`; a rule a tool can check becomes a check.

## Rules
```

Do not add `CODING_STANDARDS.md` or `IMPLEMENTATION_STANDARDS.md` to the AGENTS.md block: `tdd` reads `IMPLEMENTATION_STANDARDS.md`, the review reads both, and other agents need neither.

### Feature runner

Set up the runner in the project's own test setup. Step definitions go next to the project's other tests.

| Test framework | Runner | Skip `@approved` and `@proposed` |
| --- | --- | --- |
| Vitest | QuickPickle (Vite plugin) | its `skipTags` option, read from an environment variable so that one local run can include them |
| pytest | pytest-bdd | register the `approved` and `proposed` markers; CI runs `-m "not approved and not proposed"` |
| other | Cucumber for the language | CI runs `--tags "not @approved and not @proposed"` |

Put the skip in the CI command, not in the runner's default config, so a local run of one `@approved` scenario still works. Create `features/` with an empty `features/.gitkeep` when it is missing.

With Vitest, turn off `fsModuleCache` in the features project, because the cache does not see the skip tags: one run can reuse the skips of the run before it.

The command for one scenario must match the whole ID, because a name filter such as Vitest's `-t` also matches longer IDs that start with the same text. QuickPickle ends each test name with `(… @id-<area>-<slug> …)`, so an ID is always followed by a space or `)`. For QuickPickle, use `pnpm vitest run --project features -t '@id-<area>-<slug>[ )]'`, with the project's own runner prefix.

**Done when** the CI command exits 0, the command for one scenario runs an `@approved` scenario also right after a run of the CI command, and the command for `@id-a-b` does not run `@id-a-b-c`. Write both commands in the AGENTS.md block.

### CI

When a workflow runs the tests on push and pull request, add two steps to it. Otherwise, create `.github/workflows/features.yml` that runs on push and pull request: it checks out the repo, sets up the language, installs the dependencies, and runs the two steps.

1. The duplicate-ID check:

   ```yaml
   - name: Check for duplicate scenario IDs
     run: |
       dups=$( (grep -rho '@id-[a-z0-9-]*' features/ || true) | sort | uniq -d)
       if [ -n "$dups" ]; then
         echo "Duplicate scenario IDs. A reference written with @ also counts: write it in backticks."
         for id in $dups; do grep -rnE -- "${id}([^a-z0-9-]|\$)" features/; done
         exit 1
       fi
   ```

2. The scenarios, with the CI command.

## 5. Report

Tell the user:

- the files you wrote or changed, and the labels you created;
- the two scenario commands;
- that nothing is committed;
- when exploration found a `SPEC.md`: its scenarios move to `features/` in a separate step, and new scenarios wait for it. Say "migrate SPEC.md" to start.

The user can edit `docs/agents/*.md` directly later. Run /setup-repo again only to start over or to change the setup.
