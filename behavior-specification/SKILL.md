---
name: behavior-specification
description: "Trigger this if the user says 'behavior spec', 'feature file' or 'Given/When/Then', or asks to migrate SPEC.md."
---

# Behavior Specification

The spec is a set of Gherkin `.feature` files in `features/`. Each scenario states one behaviour that a user of the system can see: a screen, an API response, CLI output, or an error. CI runs the scenarios. This skill writes and reviews them. The caller owns interviews, code, tests and tickets.

## Unmigrated specs

Look for specs in the older format before anything else: `git ls-files -co --exclude-standard SPEC.md '*/SPEC.md'`. A listed file that exists and states this project's behaviour is an **unmigrated spec**: it still holds behaviour that is not in `features/`. When there is one:

- **The user asks to migrate:** follow [MIGRATE.md](MIGRATE.md). Only the user's request starts or continues a migration.
- **Review:** check `features/` as usual. Report each unmigrated spec as "not migrated", with its file and the sections that have no feature file. Behaviour that such a section states belongs there, not under "no scenario covers".
- **Change, or a call from another skill:** stop before any interview, scenario or code, and tell the user:

  > This project has a spec that is not migrated: <files>. New scenarios wait until it is in `features/`. Say "migrate SPEC.md" to start or continue.

## Who decides

The user decides behaviour. You write it down.

- When the caller passes behaviour stated in the user's own words (a chat message or PR comment from the user, or a ticket or bug report the user wrote or that passed through `/triage`), write the scenario as `@approved` without asking.
- Otherwise, show the user the scenario and ask before you write it.
- Stated behaviour never changes an existing scenario. When the new words contradict an existing scenario, stop, show the user the old scenario and the new words, and ask. The task is not approval to change it.
- Never change the meaning of an existing scenario, delete one, or narrow one without the user's approval for that change.

## Read first

Read the `features/` files of the areas the behaviour touches, `GLOSSARY.md`, and the ADRs in `docs/adr/` that apply. Read the code and tests before you say a behaviour is built.

Check that the project has a feature runner (QuickPickle for Vitest, pytest-bdd for pytest, or Cucumber). If it has none, report this and go on:

> Scenarios cannot be executed in this project: no feature runner. Run `/setup-repo` to add one.

## File format

```gherkin
@area-billing
Feature: Invoices
  As an account owner
  I want to download each invoice as a PDF
  So that I can send it to my accountant

  @id-billing-download-invoice @approved
  Scenario: Download a paid invoice
    Given a paid invoice "INV-7" on my account
    When I download "INV-7"
    Then I get a PDF named "INV-7.pdf"
```

- **User story:** each feature has one. "So that" is required: it is the *why* of the behaviour. When you do not know the why, ask the user. Do not write an ADR for it.
- **Area:** one `@area-<name>` tag on the `Feature` line.
- **ID:** each scenario has one `@id-<area>-<slug>` tag. The area matches the feature's area tag. Tickets, tests and PRs refer to scenarios by ID, so never rename an existing ID.
- **ID references:** inside a feature file, write a reference to another scenario's ID in backticks and without the `@`, for example "the same rule as `id-billing-download-invoice`". Only the tag starts with `@`: Gherkin reads a description line that starts with `@` as a tag line, and the duplicate-ID check counts each `@id-` as a use of that ID.
- **Steps:** Given the starting state, When one action or event, Then what the user can see. Use concrete values where they remove doubt. Say what stays unchanged when that matters.
- **Terms:** use the `GLOSSARY.md` terms exactly.
- **Outlines:** a `Scenario Outline` is one scenario with one ID. Add a new case as a new scenario with its own ID, never as a new `Examples:` row in an existing outline: a new row changes that scenario's meaning.
- **Out of scope:** code structure, helpers, algorithms and test machinery. Name an interface only when it is part of the behaviour, for example a CLI flag or an API path.

## Tags

| Tag | Meaning | In CI |
| --- | --- | --- |
| none | Agreed and built | Must pass |
| `@approved` | Agreed, not passing yet | Skipped |
| `@proposed` | Not agreed yet: an open question | Skipped |

- A `@proposed` scenario may hold the open question in its description, below the `Scenario:` line.
- `@proposed` becomes `@approved` only on the user's yes.
- `tdd` removes `@approved` when the scenario passes. Do not remove it yourself.

## New domain terms

Do not write `GLOSSARY.md` and do not call `domain-modeling`. When the behaviour needs a domain concept that `GLOSSARY.md` does not name, use a working name and report it to the caller as a new term:

- inside a grilling session, the host skill records the term;
- during implementation, the caller records the working name as a proposed glossary term in the commit message.

## Modes

### Review

Use this to check the spec. Write nothing.

Compare the scenarios with the code, the tests, `GLOSSARY.md` and the ADRs. Report:

- duplicate or missing IDs, and scenarios with no `@area` or no "so that";
- untagged scenarios that the code does not build, and tags that look stale;
- terms that differ from `GLOSSARY.md`;
- scenarios that contradict each other, the code, or an ADR;
- behaviour the code has that no scenario covers.

**Done when:** every finding is listed with its file and ID, and each change in meaning is shown as a question for the user.

### Change

Use this to add a scenario, change one, or change a tag.

1. Find the scenarios that already cover the behaviour. On a conflict, stop and ask ("Who decides").
2. Choose the tag: `@approved` for behaviour the user decided or stated in their own words, `@proposed` for an open question. When neither applies, ask the user.
3. Write or change the scenario. Change only what the user approved.
4. Check for duplicate IDs. Fix a duplicate by changing the new ID, not the old one. When the second hit is a reference, not a tag, write it in backticks ("ID references"):

   ```sh
   grep -rho '@id-[a-z0-9-]*' features/ | sort | uniq -d
   ```

**Done when:** each scenario of the work has an ID and a tag, the duplicate check prints nothing, and nothing changed in meaning without the user's approval.

## Report

Before you finish, report:

- the IDs you wrote or changed, with their tags;
- the questions for the user;
- the working names for new terms;
- the no-runner message, when the project has no runner.

## Commit

When another skill called this one, do not commit: the caller handles it. When the user started this skill directly and you wrote scenarios, call the Skill tool with "commit-decisions" after the report.
