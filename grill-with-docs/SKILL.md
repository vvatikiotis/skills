---
name: grill-with-docs
description: "Trigger this if the user says '/grill-with-docs'. Interviews the user about a plan's behaviour, domain terms and ADR-level decisions, and records the answers as scenarios in features/, GLOSSARY.md terms and ADRs. Asks nothing about code-level choices and builds nothing."
disable-model-invocation: true
---

Call the Skill tool three times, for "grilling", "domain-modeling" and "behavior-specification".

Ask the user about behaviour, domain terms and ADR-level decisions. Do not ask about code-level choices (structure, libraries, data model, names, test points): the agent decides those when it builds, inside the guardrails.

Record each decision as it is made:

- behaviour: decided behaviour becomes an `@approved` scenario, an open question a `@proposed` one (behavior-specification);
- domain terms: `GLOSSARY.md` (domain-modeling);
- ADR-level decisions: an ADR (domain-modeling), when the user accepts its offer.

When the interview is done, call the Skill tool with "commit-decisions" for the scenarios, glossary terms and ADRs. Do this also when the user ends the interview early.
