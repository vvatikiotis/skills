# Migrate from SPEC.md

Temporary. When no project has a `SPEC.md` left, remove this file, and from `SKILL.md` the section "Unmigrated specs" and the trigger in the description.

A project with a `SPEC.md`, in the root or in a subfolder, moves its scenarios to `.feature` files in `features/`. The move keeps every meaning: it changes the format, not the behaviour. Every line of `SPEC.md` lands in one place: a scenario, a description, or a leftover whose new home the user chose.

The move can take more than one session. `SPEC.md` stays unchanged until step 8. A written feature file marks its section as done: on resume, start at the next section.

When the project has more than one `SPEC.md`, do steps 2 to 8 for one file, then for the next. All of them share one `features/`, so each area name is unique across the files. Another project's `SPEC.md` is not part of this move: a reference to it stays as it is.

1. **Runner.** The project needs `features/` and a feature runner. If either is missing, tell the user to run `/setup-repo` first, and stop.
2. **Read.** Read every line of `SPEC.md`, even when the project's `AGENTS.md` says to read only some sections: each line must be mapped. Read `GLOSSARY.md` and the ADRs. Then find:
   - each file outside `.git` and dependency folders that names `SPEC.md`, and each test or script that reads it;
   - the project's own copies of skills (in `.agents/skills/` or `.claude/skills/`): they replace the user's skills of the same name, and may not know `features/` or the tags.

   Run the project's tests and doc checks, and record the result as the baseline.

   **Done when:** the file list, the skill copies and the baseline are recorded.
3. **Features.** Each `###` section that states behaviour becomes one `Feature` with an `@area-<name>` tag. Each `####` section inside it becomes a `Rule:` in that feature. Draft each feature's user story from its section. Show the user the list and the drafts, and ask for each "so that" that the section does not state.

   **Done when:** the user has accepted the list of features and every user story.
4. **Map.** Do one feature at a time. Map its section with the rules in `SKILL.md` and these rules:

   - **Cases.** Each case is one scenario with a new `@id-<area>-<slug>`: a Given/When/Then, each Given/Then pair inside a bullet, and each sub-bullet that adds a case. A sub-bullet case starts from its parent's Given. When the parent has no Given, its rule text becomes the Given: mark it *reworded*. When the section has no scenario heading, name the scenario from its case.
   - **Text.** Keep the Given/When/Then text. Change a word only to use a `GLOSSARY.md` term with the same meaning. A case with no When keeps no When.
   - **References.** A reference to a `SPEC.md` section or to "the rule above" names the feature file or the scenario ID. Write the ID in backticks and without the `@` ("ID references" in `SKILL.md`), for example a character that `id-process-home-folder-characters` refuses. Mark it *reworded*.
   - **Rules.** A rule with no Given/When/Then that a user can see (a limit, a value, a table) becomes a scenario in the same words where it can. Mark it *reworded*. A rule that cannot become a scenario is a leftover (step 5).
   - **Examples.** An example gives the step's concrete values. A full message goes in a doc string under its Then step.
   - **Descriptions.** The opening text of a section goes in the feature's description, or the rule's. Text that explains one rule (why it exists, what it prevents) goes in the scenario's description, below the `Scenario:` line.
   - **Tags.**

     | In `SPEC.md` | Tag |
     | --- | --- |
     | Implemented behavior | `@approved`: agreed, but no step definitions pass yet. `tdd` removes the tag when they do. |
     | Approved, not implemented | `@approved` |
     | Proposed, open questions, coverage gaps | `@proposed`, with the question in the scenario description |

     An open question with no Given/When/Then is a leftover (step 5).

   Show the user the feature's mapping: each `SPEC.md` line range, its scenario ID and tag. Show each bullet that became more than one scenario, and each reworded line with its old and new text side by side. Write the feature file on the user's OK.

   **Done when:** every line of the section is in the mapping, the user has accepted it, and the feature file is written.
5. **Leftovers.** List each part of `SPEC.md` that is not behaviour: design rules, threat models, out-of-scope lists, known limits, implementation notes, and open design questions with no scenario. For each, propose one of these homes: a feature's description, a doc the project already has, an issue in the project's tracker, or deletion. The user chooses.

   **Done when:** each leftover has a home the user chose.
6. **Docs.** For each doc found in step 2, propose the change, and make it on the user's OK:
   - A doc that names a `SPEC.md` section names the feature file or the scenario ID.
   - A project rule that names `SPEC.md` (in `AGENTS.md`, `docs/agents/` or a standards file) names `features/`.
   - Leftovers whose home is a doc go to that doc.

   **Done when:** no doc points to `SPEC.md` as a current document.
7. **Hand-off.** Report to the caller the work that is not this skill's:
   - each test, script and code comment that reads or names `SPEC.md`, with what it must read or name now;
   - each leftover whose home is a tracker issue;
   - each project copy of a skill from step 2.

   Ask the user which other projects name this `SPEC.md`: their references need the new place too.
8. **Delete.** When no test or script reads `SPEC.md`, ask the user, then delete it. When it was never committed, say in the question that git cannot restore it. Run the duplicate-ID check, the project's tests and the project's doc checks, and compare with the baseline. When a result is worse than the baseline, report it and stop.

**Done when:** every line of `SPEC.md` is in a scenario, a description, or a leftover home the user chose; the duplicate-ID check prints nothing; no file points to `SPEC.md` as a current document; and the tests and doc checks are no worse than the baseline.
