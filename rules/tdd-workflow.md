# TDD Workflow

When working on a new feature or a bug fix, the workflow is **Red → Green → Refactor**, in that order.

## Red — failing tests first

Always write a failing test or series of tests first, then wait for review.

Show them to the human as a **list of test descriptions** before writing assertions or implementation. The reviewer can spot missing edge cases at this stage; they can't easily spot them once the implementation exists and the tests have been shaped to fit.

## Green — smallest implementation possible

Once the test list is approved, add the smallest implementation that makes at least one more test go green.

- It's fine if a single change makes a whole class of tests pass (creating a missing class can unblock ten tests).
- Don't go further than the next green light.
- If the change doesn't make at least one more test pass, keep working until it does — but make the smallest change to flip the smallest number of tests.

## Browser verification (UI changes)

For user-facing changes, type-checking and tests verify *code correctness*, not *feature correctness*. After the tests pass, drive the UI in a real browser — through Puppeteer / Playwright / the equivalent — and confirm both the golden path and the edge cases. If you can't test the UI, **say so explicitly** rather than claiming success.

## Refactor — clean up only after green

Behaviour-preserving small steps, with tests run after each. Never refactor and change behaviour in the same commit; the diff hides each in the other.

## Bug-fix branch

Bugs follow the same workflow with one rule added: **no fixes without root cause.**

1. **Replicate** — reproduce the bug in a failing test (characterization test).
2. **Evidence** — capture the symptom and the reproducer.
3. **Diagnose** — name the root cause before changing code.
4. **Fix** — smallest change that makes the failing test pass.

Use `fix(...):` commit prefix and a `fix/<id>-<slug>` branch.

## Commit cadence

- Atomic commits, separating structural changes from behavioural changes.
- Each commit leaves the suite green.
- "WIP" commits never leave the local machine.

## Anti-patterns

- Writing tests *after* the implementation to "lock in" what was just built. Tests written this way shape themselves to the implementation, not the requirement.
- Skipping the red phase ("the test should fail first — let me check"). The red phase is what catches tests that always pass.
- Refactoring inside a feature commit. The two motions belong in two commits.
