---
name: codebase-design
description: "Trigger this when another skill asks for it, or if the user says 'deep module'."
---

# Codebase Design

Design **deep modules**: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface. Use this language and these principles wherever code is being designed or restructured. The aim is leverage for callers, locality for maintainers, and testability for everyone.

## Glossary

Use these terms exactly: don't substitute "component," "service," "API," or "boundary." Consistent language is the whole point.

**Module**: anything with an interface and an implementation. Deliberately scale-agnostic: a function, class, package, or tier-spanning slice. _Avoid_: unit, component, service.

**Interface**: everything a caller must know to use the module correctly: the type signature, but also invariants, ordering constraints, error modes, required configuration, and performance characteristics. _Avoid_: API, signature (too narrow, they refer only to the type-level surface).

**Implementation**: what's inside a module, its body of code. Distinct from **Adapter**: a thing can be a small adapter with a large implementation (a Postgres repo) or a large adapter with a small implementation (an in-memory fake). Reach for "adapter" when the seam is the topic; "implementation" otherwise.

**Depth**: leverage at the interface. The amount of behaviour a caller (or test) can exercise per unit of interface they have to learn. A module is **deep** when a large amount of behaviour sits behind a small interface, **shallow** when the interface is nearly as complex as the implementation.

**Seam** _(Michael Feathers)_: a place where you can alter behaviour without editing in that place; the *location* at which a module's interface lives. Where to put the seam is its own design decision, distinct from what goes behind it. _Avoid_: boundary (overloaded with DDD's bounded context).

**Adapter**: a concrete thing that satisfies an interface at a seam. Describes *role* (what slot it fills), not substance (what's inside).

**Leverage**: what callers get from depth. More capability per unit of interface they learn. One implementation pays back across N call sites and M tests.

**Locality**: what maintainers get from depth. Change, bugs, knowledge, and verification concentrate in one place rather than spreading across callers. Fix once, fixed everywhere.

## Deep vs shallow

**Deep module** = small interface + lots of implementation:

```
┌─────────────────────┐
│   Small Interface   │  ← Few methods, simple params
├─────────────────────┤
│                     │
│  Deep Implementation│  ← Complex logic hidden
│                     │
└─────────────────────┘
```

**Shallow module** = large interface + little implementation (avoid):

```
┌─────────────────────────────────┐
│       Large Interface           │  ← Many methods, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← Just passes through
└─────────────────────────────────┘
```

When designing an interface, ask:

- Can I reduce the number of methods?
- Can I simplify the parameters?
- Can I hide more complexity inside?

## Principles

- **Depth is a property of the interface, not the implementation.** A deep module can be internally composed of small, mockable, swappable parts; they just aren't part of the interface. A module can have **internal seams** (private to its implementation, used by its own tests) as well as the **external seam** at its interface.
- **The deletion test.** Imagine deleting the module. If complexity vanishes, it was a pass-through. If complexity reappears across N callers, it was earning its keep.
- **The interface is the test surface.** Callers and tests cross the same seam. If you want to test *past* the interface, the module is probably the wrong shape.
- **One adapter means a hypothetical seam. Two adapters means a real one.** Don't introduce a seam unless something actually varies across it.

## Designing for testability

Good interfaces make testing natural:

1. **Accept dependencies, don't create them.**

   ```typescript
   // Testable
   function processOrder(order, paymentGateway) {}

   // Hard to test
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```

2. **Return results, don't produce side effects.**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **Small surface area.** Fewer methods = fewer tests needed. Fewer params = simpler test setup.

## Relationships

- A **Module** has exactly one **Interface** (the surface it presents to callers and tests).
- **Depth** is a property of a **Module**, measured against its **Interface**.
- A **Seam** is where a **Module**'s **Interface** lives.
- An **Adapter** sits at a **Seam** and satisfies the **Interface**.
- **Depth** produces **Leverage** for callers and **Locality** for maintainers.

## Rejected framings

- **Depth as ratio of implementation-lines to interface-lines** (Ousterhout): rewards padding the implementation. We use depth-as-leverage instead.
- **"Interface" as the TypeScript `interface` keyword or a class's public methods**: too narrow: interface here includes every fact a caller must know.
- **"Boundary"**: overloaded with DDD's bounded context. Say **seam** or **interface**.

## Boundary changes need evidence

Here, a **boundary** is the seam or interface between a module and its callers, or between two modules. It does not mean DDD's bounded context.

Use this before a change that:

- adds or changes what callers of an exported interface must know: operations, inputs, invariants, ordering, errors, side effects, configuration, compatibility, or relevant performance behaviour;
- changes a package, CLI, file-format, schema, or external contract;
- adds or changes a seam or adapter;
- moves responsibility between modules, or splits or merges modules.

Skip it for a private helper or an internal refactor that leaves callers and module responsibilities unchanged.

### Evidence test

For each new or changed interface, seam, adapter, or module boundary, answer:

1. **What does it isolate?** Name the protocol, resource, invariant, policy, transaction, failure mode, or hard design decision.
2. **What is the present evidence?**
   - Counts: a scenario or approved requirement, an ADR, a current external contract, current deployment or ownership configuration, two or more current implementations, protocol or policy knowledge duplicated in current callers, or complexity already present.
   - Does not count on its own: a possible future implementation, a test fake, file length or method count, style preference, callers using different methods, or "reusable someday".
3. **Who benefits?** Name a current caller, or one the approved work adds, and the knowledge it no longer needs.
4. **Is complexity reduced?** Count the whole interface. If the same complexity comes back as flags, optional-field combinations, caller-managed ordering, or error handling, the module is not deeper.

### Choose the smallest design that passes

- No evidence: keep the direct design.
- Evidence for a dependency boundary: add the smallest seam and adapter. Keep them internal unless callers must depend on the contract.
- Distinct current caller roles: use separate entry points over one implementation only when this removes real coupling.
- Independent responsibilities: split modules only when the work needs it and they share no invariant, state, transaction, or policy.
- Cohesive behaviour, poor internals: keep the interface, improve the inside.

Never add a public operation with no current caller and no approved requirement. Never expose internal steps so callers can rebuild orchestration or policy.

### When evidence is incomplete

Keep behaviour and public names. Add no abstraction. Make the smallest change you can reverse. Do not widen the task.

### Record

Write each boundary decision and its evidence in the commit message.

### Stop and ask the user when

- the change needs a behaviour decision no scenario covers;
- the change conflicts with an ADR or another guardrail.

### Stop and point to a grilling session when

The choice is ADR-level: hard to reverse, surprising without context, and a real trade-off. Do not ask for the decision. Tell the user: "This is an ADR-level decision. It needs a /grill-with-docs session."

## Going deeper

- **Deepening a cluster given its dependencies**, see [DEEPENING.md](DEEPENING.md): dependency categories, seam discipline, and replace-don't-layer testing.
- **Exploring alternative interfaces**, see [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md): spin up parallel sub-agents to design the interface several radically different ways, then compare on depth, locality, and seam placement.
