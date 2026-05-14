# Design Principles

## Core Philosophy
- **Manage complexity ruthlessly.** Every decision should reduce cognitive load. Optimise for the reader.
- **Make change easy, then make the easy change.** Localise modifications, minimise risk.
- **Empiricism over dogma.** Validate through working software and fast feedback.
- **Pull complexity downward.** Simple interfaces over simple implementations (deep modules).
- **When in doubt, choose the boring solution.**

## Construction
- Names reveal intent; length proportional to scope; use domain vocabulary.
- Functions: small, **one level of abstraction**, few arguments (≤3), no hidden side effects.
- **Command-Query Separation**: do something OR answer something, not both.
- **Consistent abstraction level**: every statement in a method should operate at the same level. Don't mix high-level orchestration (`this.notify(...)`) with low-level details (raw query construction) in the same method body.
- **Early returns over tracker variables.** When a method initialises a result variable, conditionally updates it across branches, and returns at the bottom, it almost always reads cleaner as a sequence of early returns. The "no work to do" cases return immediately; the happy path lands at an unindented return at the end. Eliminates the tracker, removes a level of indentation from the success path, and lets each return carry its own intent.
- **Program to interfaces, not implementations.** Depend on abstractions. When behaviour varies, create implementations behind an interface rather than branching on type checks.
- **SOLID principles**: strictly adhere — Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion. When tempted to add a conditional branch for a new case, consider whether a new implementation class better encapsulates the different behaviour.
- **DRY**: every piece of knowledge should have a single, authoritative representation.
- **Rule of Three**: tolerate duplication twice; extract on the third occurrence. Balances DRY against premature abstraction.
- **YAGNI**: don't build for hypothetical future requirements. Solve the problem at hand.
- **KISS**: the simplest solution that works is the best solution.
- Comments explain **why**, not what; delete commented-out code.
- No "this is for the X flow" comments — they belong in the PR description and rot as the codebase evolves.

## Tell, Don't Ask

Tell objects what to do instead of querying their state and deciding for them. This applies to **predicates too** — encapsulate state checks as named methods on the object that owns the state. Write `user.isAdmin()` not `user.role.name === 'Admin'`.

**In practice:**
- **Controllers** tell actions/services to do work, then render the result. They don't interrogate models to make business decisions.
- **Actions** tell models and services to perform operations. They orchestrate, not micromanage.
- **Services** encapsulate decisions. Callers tell them what to do; they decide how.
- **Models** own behaviour related to their data. Put status transitions, validation checks, and computed properties on the model.

**Anti-pattern: interrogating object internals.** Never reach through chains. If the predicate doesn't exist, add it to the model — never compose one externally.

## Error Handling
- Fail fast: detect and report at the earliest point.
- Provide context: what happened, where, what to do.
- Don't return null; don't pass null — use null objects, optionals, or throw.
- Validate inputs at boundaries; assert invariants internally.

## Refactoring
- Tidy first: small structural improvements before adding features.
- **Never refactor and change behaviour simultaneously**; separate commits.
- Rule of three: refactor on the third duplication.
- Small, behaviour-preserving transformations; run tests after each step.

## Anti-Patterns to Avoid
- Premature optimisation, premature abstraction.
- Speculative generality ("we might need this someday").
- Big-bang rewrites (prefer incremental improvement).
- Clever code that's hard to understand.
- Shallow modules with complex interfaces.
- Anemic domain models (data without behaviour).
- **Interrogating object internals**: never reach through chains; the object owns its state.
- **Forced DRY on incidental duplication**: do not extract a shared abstraction just because two pieces of code look alike. If they belong to different bounded contexts, encode different domain concepts, or are likely to evolve independently, the similarity is incidental — extracting a shared abstraction couples the contexts and forces every future change to consider both. Prefer two clear, separate components over one shared component with conditional flags or audience-aware props.

## Decision Framework
1. **Does it reduce complexity?** Simpler is better.
2. **Does it make change easier?** Flexibility has value.
3. **Is it testable?** If not, reconsider the design.
4. **Does it follow established patterns?** Consistency aids understanding.
5. **What's the cost of being wrong?** Reversible decisions need less deliberation.

**Design it twice**: for significant decisions, consider at least two alternatives and compare trade-offs.
