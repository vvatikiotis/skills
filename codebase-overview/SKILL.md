---
name: codebase-overview
description: "Trigger this if the user says '/codebase-overview'. Writes a maintainer's map of an unfamiliar codebase: its modules, seams, call paths, and the areas that are safe or risky to change. Suggests no improvements and changes no repo files."
disable-model-invocation: true
---

# Codebase Overview

Build a maintainer-oriented map of the codebase.

The goal is to help a new contributor understand:

1. what the main **Modules** are
2. what each Module’s **Interface** requires callers to know
3. where the important **Seams** are
4. which Modules call which others
5. each Module’s `Current strength` and `Current depth`
6. where change has good **Locality** and where it spreads

Before analysis, call the Skill tool with "codebase-design" and use its vocabulary for architectural concepts. Preserve repository-specific terms for business concepts, explaining their architectural mapping when needed.

## Process

### 1. Read the repo’s own language first

Read:

- `GLOSSARY.md` if present
- relevant ADRs in `docs/adr/` if present
- top-level `README*`
- package/app entrypoints and top-level manifests

Use the repo’s domain terms when naming modules.

**Done when:** you can summarize the system’s purpose, identify its main entrypoints, and name the domain terms relevant to the overview.

### 2. Explore structurally

Build a high-level map of:

- entry points
- top-level directories/packages
- major modules
- key call paths
- integration seams
- adapters to external systems
- persistence seams
- transport seams
- test seams

Prefer structure over file-by-file summary.

**Done when:** you can name the main entrypoints, major modules, key seams, and important call paths—typically 2–4—while keeping the analysis structural.

### 3. Identify the important modules

When evaluating important modules, read [MODULE_EVALUATION.md](MODULE_EVALUATION.md), apply its evaluation rules, and capture every required field.

Support each `Current depth` and `Current strength` judgment with at least one concrete interface, dependency, caller, or change-locality observation.

**Done when:** each important module in the report has evidence supporting its `Current depth` and `Current strength` labels.

### 4. Explain the codebase as a maintainer map

Read and follow [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md). Write for a new maintainer: prioritize breadth, name concrete paths, use the repo’s domain language, distinguish facts from inference, and preserve uncertainty.

**Done when:** the report names where to start reading, the important call flows—typically 2–4—safe-change areas, and risky spread-prone areas.

Produce the overview only. It maps the codebase and suggests no improvements. When the user asks for improvements, tell them: "For improvements, run `/improve-codebase-architecture`." Do not modify repository files unless the user separately requests implementation changes.
