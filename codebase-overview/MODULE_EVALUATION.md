# Module Evaluation

Use this reference when assigning `Current strength` and `Current depth` in a codebase overview report.

## Required fields per module

For each important module, capture:

- **Purpose** — what responsibility it owns
- **Interface** — what callers must know to use it correctly
- **Callers** — who depends on it
- **Dependencies** — what it relies on
- **Seam** — where behavior can be changed or swapped
- **Current depth** — `Deep`, `Mixed`, or `Shallow`
- **Current strength** — `Strong`, `Mixed`, or `Weak`

## Current strength

`Current strength` is a judgment about whether the Module currently earns its keep.

- `Strong`: deleting it would likely cause important logic to spread across callers
- `Mixed`: the Module has useful ownership, but some complexity still leaks across the Interface or is split awkwardly nearby
- `Weak`: deleting it would mostly remove indirection and confusion

## Current depth

`Current depth` is a judgment about the current Interface relative to the current Implementation.

- `Deep`: the Interface hides meaningful Implementation complexity and gives callers Leverage
- `Mixed`: part of the complexity is hidden well, but callers still need to know too much
- `Shallow`: the Interface exposes nearly as much complexity as the Implementation

## Strong module heuristics

A strong module usually:

- has a small interface
- hides meaningful complexity
- gives callers leverage
- concentrates change and bug-fixing in one place
- supports testing through its interface

## Weak module heuristics

A weak or shallow module usually:

- has an interface nearly as complex as the implementation
- mostly passes data through
- leaks complexity into callers
- forces maintainers to bounce across many files
- is hard to test through its own interface

## Deletion test

Apply the deletion test:

- If deleting the module would cause important logic to reappear across many callers, the module is probably earning its keep.
- If deleting it mostly removes indirection and confusion, the module is probably shallow or weak.

## Reporting rule

Make the scope explicit:

- `Current strength` and `Current depth` describe the module as it exists now.
- A module can be `Strong` today and still be a future deepening candidate.
- Do not confuse current quality with lack of future refactoring opportunity.
