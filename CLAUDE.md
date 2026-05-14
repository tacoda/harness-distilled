# CLAUDE.md

This file provides guidance to AI coding agents (such as Claude Code) when working in this repository. Copy and edit when bootstrapping a new project from the distilled harness.

> Replace bracketed placeholders. Delete sections that don't apply. Keep the iron laws.

---

## Project Overview

**[Project Name]** is **[one-sentence purpose]**. **[High-level architecture or domain framing]**.

**Tech stack:** [language(s), framework(s), database, runtime versions]
**Infrastructure:** [container runtime, orchestration, hosted infra]
**Growth direction:** [the path forward — "all new features go through the API + SPA; legacy server-rendered views are bug-fix only"]

---

## Operating constraints (the iron laws)

These are non-negotiable. Bypassing one is a release blocker, not a style choice.

1. **MOCKS ONLY IN ADAPTER INTEGRATION TESTS.** Everywhere else, fakes and spies behind ports. See `rules/testing.md`.
2. **NO ENV READS OUTSIDE CONFIG FILES.** Application code uses `config(...)`. See `rules/config-not-env.md`.
3. **NO COMMITS WITH FAILING PRE-COMMIT CHECKS.** See `rules/pre-commit-verification.md`.
4. **NO COMPLETION CLAIMS WITHOUT FRESH EVIDENCE.** See `rules/verification-before-completion.md`.
5. **NO UNPINNED DEPENDENCIES.** See `rules/dependencies.md`.
6. **NO PII OR SECRETS IN LOGS, METRICS, OR TRACES.** See `rules/observability.md`.
7. **NO CO-AUTHORS / NO AI ATTRIBUTION** in commit messages, PR descriptions, or tickets. See `rules/commits.md`.
8. **EVERY PORT INTERFACE NAME STARTS WITH `For`.** See `rules/port-naming.md`.
9. **EVERY FLAG HAS A LIFECYCLE END-DATE OR REMOVAL TICKET AT BIRTH.** See `rules/feature-flags.md`.
10. **EVERY DEV COMMAND GOES THROUGH THE TASK RUNNER.** Never invoke the underlying tool directly. See `rules/task-runner.md`.

---

## Architecture

The application is built as **ports and adapters** (hexagonal architecture). Application code talks to port interfaces; adapters wrap real-world concerns. Tests use in-memory adapters; production wiring binds real ones. See `rules/architecture.md` and `rules/port-naming.md`.

**Layout (generalised):**

```
app/
  Application/<Context>/Ports/             ← For<UseCase> interfaces
  Application/<Context>/Actions/           ← use cases that orchestrate via ports
  Application/<Context>/Dto/               ← immutable data crossing the port boundary
  Infrastructure/<Tech>/<Context>/         ← production adapters

tests/
  Support/InMemory/<Context>/              ← in-memory adapters for tests
  Unit/Application/<Context>/              ← use-case tests (no real infra)
  Unit/Infrastructure/<Tech>/<Context>/    ← adapter integration tests
```

**Bounded contexts in use:** [list them]

---

## Two paths (if migrating)

| Path | Server layer | UI layer | Status |
|---|---|---|---|
| **Legacy** | [legacy controllers] | [legacy views] | bug fixes only |
| **Growth** | [API controllers] | [SPA / native client] | all new features |

See `rules/growth-direction.md`. Bug fix in a legacy-only domain → fix in the legacy controller. New feature anywhere → build the API endpoint and growth-path UI; do not extend legacy controllers.

---

## Workflow

Every change goes through a ticket. The ticket-driven flow is segmented into singular skills (capture, plan, choose, refine, implement, review, revise, triage, check-in, merge, verify). There is no orchestrator that loops over an Epic and dispatches parallel implementers — implementation is **always** singular: one ticket → one PR. Parallelism comes from `git worktree`s.

See `rules/ticket-workflow.md` for the full state machine and skill catalog. Status transitions owned by the agent:

| Transition | Owned by |
|---|---|
| `To Do → In Progress` | agent (implement kickoff) |
| `In Progress → In Review` | agent (implement done) |
| `In Review → In Staging` | agent (after squash-merge) |
| `In Staging → Done` | **user** — production release decision |

The parent Epic / parent card is never transitioned by any skill.

---

## Pre-Commit Verification

**Run pre-commit checks immediately before `git commit` — every time, no exceptions for code changes.** Use `task pre-commit` to auto-detect scope and run the right checks.

The single exception is **docs-only changes** — `*.md`, `*.txt`, `LICENSE`. The moment the diff includes anything compilable, runnable, or interpreted, the full gate is back.

See `rules/pre-commit-verification.md` for the full matrix.

---

## Common commands

All local development runs through the task runner. **Never run the underlying tool directly** — always go through the task target. Coreutils (`ls`, `grep`, `git`, etc.) are fine.

```bash
task                  # show all available tasks
task setup            # full first-time setup
task up               # start dev containers
task down             # stop dev containers
task install          # install dependencies
task lint             # run all checks (formatter, linter, type-checker)
task test             # run all tests
task test-fast        # run only the fast (use-case) tier
task pre-commit       # the pre-commit gate
task fresh            # fresh migrate + seed
task shell            # shell into the dev container
```

If a target doesn't exist or isn't flexible enough, add it. See `rules/task-runner.md`.

---

## Change approval flow

During implementation, auto-accept edits. When changes are ready to commit:

1. **Self-review** — spawn the self-review and security agents in parallel on the diff.
2. **Show diff** — present all changes and agent findings; ask for feedback.
3. **If feedback given** — update the relevant rule file in `rules/` to capture the pattern, reload it, then re-apply the changes.
4. **If approved** — run pre-commit checks via `task pre-commit`.
5. **If checks pass** — commit and push.
6. **Create or update PR** — assign to the requesting user (`gh pr create --assignee @me`).
7. **CI failures** — analyze and fix. Don't block code review or refactoring while waiting for CI.

---

## Pointers

- `HARNESS.md` — the five pillars.
- `rules/*.md` — every rule referenced above; behavioural specs.
- `[product-doc].md` — domain language, user roles, business rules. **[Link your equivalent]**.
