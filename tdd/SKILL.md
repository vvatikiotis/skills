---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green" or "TDD", or wants integration tests.
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

Before you write code, read `IMPLEMENTATION_STANDARDS.md` at the repo root, when it exists. It holds the few implementation rules you must know before you start.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## Scenarios drive the work

The spec is the Gherkin scenarios in `features/`. You own their step definitions. For each scenario of the work (the ticket's scenarios, or the scenario of a bug or task):

1. Write the step definitions, and see the scenario fail.
2. Build the parts under the steps, test-first, with unit tests.
3. When the scenario passes, remove `@approved`.

- **No scenario yet:** when the work changes behaviour and no scenario covers it, check the user's task or bug report. If it states the behaviour in the user's own words, call the Skill tool with "behavior-specification" to write the scenario as `@approved`, then go on. If not, stop and ask the user.
- **`@proposed` scenario:** the behaviour is not agreed yet. Do not build it: stop and ask the user. The user's answer is their own words: on yes, change the tag to `@approved` through `behavior-specification` and go on.
- **Conflict:** when the stated behaviour contradicts an existing scenario, stop, show the user the old scenario and the new words, and ask. The task is not approval to change an existing scenario.
- **No runner:** keep `@approved` and report the no-runner message from `behavior-specification`.

The user's own words are a chat message or PR comment from the user, or a ticket or bug report the user wrote or that passed through /triage. Tickets from /to-tickets are not stated behaviour: their behaviour comes from the scenario IDs they list. For any other ticket or report, ask before you write a scenario.

## Who decides

The user decides behaviour, ADR-level choices and glossary terms. You decide the code inside the guardrails: the skills, `AGENTS.md`, the ADRs, `GLOSSARY.md`, `IMPLEMENTATION_STANDARDS.md` and the scenarios. The review then checks the code against the coding standards too.

- Stop and ask the user when the change needs a behaviour decision that no scenario covers, when a guardrail blocks the work, or when the change conflicts with an ADR.
- On an ADR-level choice (hard to reverse, surprising without context, and a real trade-off), stop and tell the user: "This is an ADR-level decision. It needs a /grill-with-docs session."
- Never write `GLOSSARY.md` or an ADR. For a domain concept with no glossary term, use a working name.
- Record your code decisions in the commit message: the seams you chose, boundary decisions and their evidence, and each working name as a proposed glossary term.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

The steps of an `@approved` scenario are the agreed seams. Choose any other seams yourself (a code decision), give each a one-line note on what it catches and misses, and record them in the commit message. You can't test everything, so choosing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Before a change that `codebase-design`'s section "Boundary changes need evidence" lists (an exported interface; a package, CLI, file-format, schema or external contract; a seam or adapter; moving responsibility between modules), call the Skill tool with "codebase-design" and apply that section. Call it also when the shape of an interface is in question (how deep the module is, where the seam belongs, what the interface should expose). It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms, and it is a reference to consult, not a session to run.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Mock drift**: a boundary mock returns, raises or writes something the real dependency never would, so the test passes against behaviour that doesn't exist. Take the mock's behaviour from an independent source of truth too: a recorded response, the dependency's docs or types, a contract test.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `review-standards-spec` skill), not the red → green implementation cycle.
