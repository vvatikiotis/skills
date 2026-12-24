# Codebase Overview Report

## 1. Codebase summary

[One short paragraph:

- what the system is
- how it is divided
- where a new maintainer should orient first
]

## 2. Module map

For each important module:

### [Module name]

- **Purpose:** [what it owns]
- **Files / location:** [paths]
- **Interface:** [what callers must know]
- **Callers:** [main dependents]
- **Dependencies:** [main things it calls]
- **Seam:** [where behavior can be changed/swapped]
- **Current depth:** [Deep / Mixed / Shallow]
- **Current strength:** [Strong / Mixed / Weak]
- **Why:** [short explanation in terms of leverage/locality/interface size]
- **Maintainer note:** [if needed, clarify whether this is a good current Module that still has future deepening opportunity]

Repeat for each major module.

## 3. Important call flows

Describe the main flows that matter to a maintainer.

### [Flow name]

- **Starts at:** [entrypoint]
- **Path:** [module A → module B → module C]
- **Key seam(s):** [where substitutions or integrations happen]
- **Maintainer note:** [why this flow matters]

Repeat as needed.

## 4. Current strong vs weak modules

Use this section for current state, not future refactor priority.

### Strong modules

#### [Module name]

- **Why it is strong:** [small interface, hidden complexity, locality, leverage]
- **Evidence:** [specific examples]

### Weak or shallow modules

#### [Module name]

- **Why it is weak:** [pass-through, leaks complexity, broad interface, etc.]
- **Evidence:** [specific examples]
- **Maintainer cost:** [what becomes harder]

### Ambiguous / worth deeper review

#### [Module name]

- **Why ambiguous:** [unclear ownership, mixed responsibilities, uncertain seam]

## 5. Seams and adapters

### External system seams

- [module / seam / adapter]

### Persistence seams

- [module / seam / adapter]

### Transport seams

- [module / seam / adapter]

### Configuration seams

- [module / seam / adapter]

### Test seams

- [module / seam / adapter]

## 6. Maintainer advice

### Start here

- [best files/modules to read first]

### Safe places to change

- [areas with good locality]

### Risky places to change

- [areas where logic is scattered or seams are weak]

### Places that currently require too much bouncing

- [cross-cutting or shallow areas]

## 7. Confidence and uncertainties

- **High confidence:** [claims strongly supported by code/docs]
- **Medium confidence:** [reasonable inferences]
- **Low confidence / open questions:** [needs confirmation]
