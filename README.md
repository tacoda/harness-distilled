# Harness — Distilled

This is a distilled, language- and framework-agnostic harness extracted from a working production codebase. It captures the preferences and discipline that turn an AI coding agent into a reliable collaborator — and a human engineer into a more deliberate one.

The harness is organized around **one workflow**: moving a ticket (a unit of work) from idea to production. Every preference, rule, and constraint lives somewhere on that path. The README walks the path level by level. Each level names the rules that apply and explains why they matter at that step.

---

## What's in this repository

```
harness-distilled/
├── README.md          ← this file: the workflow, level by level
├── HARNESS.md         ← the five pillars that hold the system together
├── CLAUDE.md          ← project-guidance template to drop into a new repo
└── rules/             ← standalone rules referenced by the README
    ├── design-principles.md
    ├── architecture.md            (ports & adapters)
    ├── port-naming.md
    ├── testing.md                 (Chicago TDD, fakes-over-mocks)
    ├── tdd-workflow.md
    ├── git-workflow.md
    ├── commits.md
    ├── pre-commit-verification.md
    ├── verification-before-completion.md
    ├── config-not-env.md
    ├── feature-flags.md
    ├── security.md                (OWASP-shaped checklist)
    ├── observability.md
    ├── dependencies.md
    ├── prohibited-patterns.md
    ├── task-runner.md             (Docker + Make abstraction)
    ├── worktrees.md
    ├── session-hygiene.md
    ├── agent-modes.md             (paired / solo / autopilot)
    ├── growth-direction.md        (legacy vs growth path)
    └── ticket-workflow.md         (the segmented "skills" pattern)
```

The rules are short on purpose — full of iron laws, golden rules, and tables. They are the long-term memory of the harness; the README is the narrative that connects them.

---

## Core preferences (in one paragraph)

The architecture is **hexagonal** — application code talks to port interfaces; adapters wrap the real world. The development environment is **containerised** — every dev command goes through the same image so "works on my machine" is reduced to one machine: the container. The test style is **Chicago / classical TDD** — fakes and spies behind ports, state verification by default, no internal mocks. The build surface is a **task runner** (Make) that abstracts every concrete tool — agents and humans run `task lint` / `task test`, not the underlying tool. Git is **trunk-based** with small atomic commits, conventional messages, and rebased branches. Tickets move through a **fixed status pipeline** owned by the agent up to the staging boundary, where the human owns the production decision. Every preference below is a refinement of one of those five.

---

## The workflow at a glance

```
   Idea
    │
    ▼
┌───────────────────────┐
│ Level 1 — Capture     │  one change per ticket; spec-up-front for fuzzy work
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 2 — Plan        │  decompose Epics by bounded context, not by layer
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 3 — Choose      │  pick the next card; refine before pickup
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 4 — Implement   │  TDD; ports & adapters; classical fakes
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 5 — Verify      │  pre-commit checks; fresh evidence; browser smoke
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 6 — Review      │  self + security agents; PR comments; rule updates
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 7 — Ship        │  squash-merge; transition to staging; tear down
└───────────────────────┘
    │
    ▼
┌───────────────────────┐
│ Level 8 — Post-ship   │  triage shipped-card feedback; user owns release
└───────────────────────┘
    │
    ▼
 Production
```

Each level below describes (a) what happens, (b) which preferences apply, and (c) the rules that govern them.

---

## Level 0 — Foundation: the harness itself

Before the workflow, there's the system that runs it. The harness has **five pillars**, four that the agent works through and one that holds them together. See `HARNESS.md` for the full definition; the pillars are summarized here because every other level reaches back to them.

| Pillar | What it is | Where it lives |
|---|---|---|
| **Guidance** | Prose the agent reads before writing — design, security, commit rules | `CLAUDE.md`, `HARNESS.md`, `rules/*.md` |
| **Guardrails** | Mechanical checks the agent runs and cannot bypass | the task runner (`task lint`, `task test`) |
| **Workflows** | Institutional knowledge as runnable procedures | agents, skills, slash-commands |
| **Flywheel** | Every review updates a rule; next conversation starts smarter | the feedback loop into `rules/` |
| **Discipline** | The practices that keep the rest fresh | boy-scout rule, dead-code removal, debt maps |

### Operating modes — pick the cadence

The same harness runs at three speeds. See `rules/agent-modes.md`.

- **Paired (default).** Pair-programming cadence. The agent asks for feedback at each phase boundary. The human drives the pace.
- **Solo.** The agent works independently but raises a hand on hard problems — ambiguity, conflicting rules, inscrutable failures, choices with non-trivial consequences.
- **Autopilot.** Maximally autonomous. The agent makes best-effort decisions on ambiguity, notes them inline, and surfaces every assumption in a structured log at the end of the run.

All modes preserve plan-first behaviour, scaffolding safety (never silently overwrite a user's file), and human ownership of commits and pushes. Mode only changes when the agent asks; not what it produces.

### Memory and session hygiene — what survives across sessions

What survives a `/clear`: rules in `rules/`, the top-level guidance docs, feature docs. What doesn't: per-conversation discoveries. If a discovery is worth keeping, **promote it to a rule first, then clear.** See `rules/session-hygiene.md`.

Reset triggers:
- Corrected twice on the same thing → `/clear` and re-prompt with the lesson built in.
- Direction changed (different feature, different file, different intent) → `/clear`.
- Past ~45 minutes of active work → `/compact`.

Long sessions drift. Treat `/clear` as a tool, not as failure.

---

## Level 1 — Capture: turning an idea into a ticket

**Goal:** convert a rough idea into a single, well-shaped ticket on the backlog.

### Preferences at this level

- **One change per ticket.** A reviewer should be able to read the resulting diff in one sitting and explain it back. Bundling unrelated changes is the most common defect in this layer.
- **Spec-up-front for fuzzy work.** If scope is unclear, write a short spec doc before the ticket — Socratic dialogue with 2–3 approaches, a decision, and consequences. Don't argue scope inside the ticket description.
- **Capture only the change, not the cause.** The ticket says what to do; the *why* belongs in the linked spec / ADR / RFC, not buried in the ticket body.
- **Land on the backlog by default.** Capture is not promotion. Promotion to the board (i.e. making it visible to "what's next?") is a deliberate second step.

### When to write something heavier than a ticket first

- **Brainstorm** — fuzzy idea, multiple plausible shapes. Output: a spec doc, then a ticket.
- **ADR** (Architectural Decision Record) — a decision that future readers will want to understand the reasoning behind. Captures context, options, decision, consequences.
- **RFC** (Request for Comments) — a proposal that needs feedback *before* a decision is made.
- **Threat model** — a feature that touches authentication, authorization, data exposure, or external trust boundaries. Output: assets, entry points, STRIDE threats, mitigations — before implementation, not after.

The discipline isn't "write more documents." It's *the document that fits the question.* A reversible decision deserves less ceremony than an irreversible one (see `rules/design-principles.md` → Decision Framework).

### Rules that apply

- `rules/ticket-workflow.md` — the capture skill and the backlog-vs-board distinction.
- `rules/design-principles.md` — the "Decision Framework" section.

---

## Level 2 — Plan: decomposing an Epic into children

**Goal:** turn a multi-card initiative into a set of singular cards, each implementable in one PR.

### Preferences at this level

- **Decompose by bounded context, not by layer.** A card titled "add migration, then add API, then add UI" is a layer-cake — it fights every reviewer because no single PR is a coherent change. Cards titled "claim approval works end-to-end for HR" and "claim denial works end-to-end for HR" are bounded contexts — each lands as one shippable PR.
- **Bake inventory into each child card.** Don't file an upfront "analysis" gate card whose only output is a list. Whatever inventory you'd produce, put it in the relevant child's description.
- **Use `blocks` / `blocked by` links.** The order is data, not folklore.
- **Never touch the parent Epic's status.** The Epic completes when its children do — the agent doesn't transition it. Same for any parent card.
- **No orchestrator skill.** Implementation is always singular: one card → one branch → one PR. Parallelism comes from running multiple worktrees, not from running one mega-process across many cards.

### Outputs of planning

Each child card carries:
- A title that names the change, not the implementation steps.
- A description with the inventory / context needed to implement, with no reach-back to the planning doc.
- Links to its dependencies (`blocks`, `blocked by`) and to the parent.
- Acceptance criteria — what "done" looks like, in observable terms.

### Rules that apply

- `rules/ticket-workflow.md` — the plan skill and the "no upfront inventory gate" rule.
- `rules/design-principles.md` — "Pull complexity downward," "small batches."

---

## Level 3 — Choose & Refine: picking the next card

**Goal:** identify the next card to implement, and polish it just enough to be implementable.

### Preferences at this level

- **Rank by priority, blocking dependencies, age** — in that order. Old + unblocked + high-priority wins.
- **Refine before pickup.** A card with vague acceptance criteria, missing context, or implicit assumptions costs more in flight than out of flight. Score against a quality checklist *before* committing to implement.
- **The refine step is read-write — it can edit the card after approval.** Choose is read-only — it recommends, it doesn't move anything.
- **No status transition at this level.** The card stays in its column. Status moves at implement-kickoff, not at choose-time.

### Rules that apply

- `rules/ticket-workflow.md` — choose and refine skills.

---

## Level 4 — Implement: TDD inside a hexagon

**Goal:** take one card from `To Do` to the gate of `In Review`, with code that is reviewed, tested, and consistent with the codebase's standards.

This is the densest level. Every other preference in the harness lands here in one form or another.

### Phase 4.0 — Kickoff

- **Transition the card.** `To Do → In Progress`. The agent owns this transition.
- **Branch from a fresh trunk.** `git fetch origin main` first; branch from `origin/main`, never from a stale local copy.
- **Name the branch with the card id.** `<ID>/<short-slug>`. The slug is kebab-case and describes the change, not the ticket title verbatim.
- **Stand up an isolated workspace.** For anything non-trivial, run in a git worktree with its own container stack. Worktrees keep parallel work from colliding on host resources and let you kill one branch's environment without disturbing another. See `rules/worktrees.md`.

### Phase 4.1 — Red: failing tests first

- **Write the failing tests before the implementation.** Present them as a numbered list of test descriptions for review *before* writing assertions or code. This is the most expensive corner to cut: tests written after implementation drift to fit the implementation rather than the requirement.
- **Use the right test tier.** Most behaviour belongs at the use-case tier — the Action under test wired to in-memory adapters that implement the port interfaces. The use-case tier runs in milliseconds, scales to thousands of tests, and parallelises cleanly. Integration tests exist for adapter behaviour and HTTP-stack assertions, not as the default tier. End-to-end tests cover happy paths for each role, no more.
- **Classical / Chicago-style.** State-based verification by default. Feed input, check output and observable state on the fake.
- **MOCKS ARE ONLY ACCEPTABLE IN ADAPTER INTEGRATION TESTS.** This is an iron law. The production adapter that wraps a framework facade (mailer, queue, event bus, storage, HTTP client) is itself code under test, and verifying it requires asserting that it delegates correctly to the framework — that's the one place mocks (and framework `::fake()` helpers) earn their keep. Everywhere else, fakes and spies behind ports replace every use of mocking libraries. There is no "transitional" carve-out: if a collaborator has no port yet, the port-ification *is* the work.
- **"Built-in" framework fakes are mocks.** Anything that swaps the real implementation with a recording double in global facade state and is verified via `::assertSent()` / `::assertDispatched()` is a mock by every meaningful definition. They follow the same rule — only in adapter integration tests for the adapter that wraps them. Outside that scope, replace with a port + recording adapter.
- **Behavior verification is the last resort.** Use it only when there's no observable state to assert against (e.g., confirming an outbound webhook fired). Prefer a recording fake that captures *what* was sent over a mock that captures only *that* it was sent.

### Phase 4.2 — Green: smallest change

- **Implement the smallest change that makes one more test go green.** It's fine if a single change happens to make a whole class of tests pass (creating a missing class can unblock ten tests). Don't go further.
- **One level of abstraction per method.** Every statement in a method body should operate at the same level. Don't mix high-level orchestration with low-level details.
- **Early returns over tracker variables.** A method that initializes a result variable, conditionally updates it across branches, and returns at the bottom almost always reads cleaner as a sequence of early returns. Eliminates the tracker, removes a level of indentation from the success path, and lets each return carry its own intent.
- **Tell, Don't Ask.** Tell objects what to do instead of querying their state and deciding for them. Predicates live on the object that owns the state (`user.isAdmin()`, not `user.role.name === 'admin'`). If the predicate doesn't exist, add it to the model.
- **Program to interfaces, not implementations.** When behaviour varies, create implementations behind an interface rather than branching on type checks. SOLID, strict.
- **Names reveal intent.** Length proportional to scope. Use domain vocabulary, consistently. Names are the first comment; well-named identifiers make most other comments redundant.
- **Comments explain *why*, not *what*.** The diff already says what. If removing a comment wouldn't confuse a future reader, don't write it.
- **No "this is for the X flow" comments.** Comments referencing the current task, fix, or callers belong in the PR description and rot as the codebase evolves.

### Phase 4.3 — Hexagonal architecture: where things live

The application is built as **ports and adapters**. The discipline is worth its weight in test speed alone — use-case tests run in milliseconds against in-memory adapters, not minutes against a real database.

The layout (generalized; substitute your own language's idioms):

```
app/
  Application/<Context>/Ports/             ← use-case-named port interfaces
  Application/<Context>/Actions/           ← use cases that orchestrate via ports
  Application/<Context>/Dto/               ← immutable data crossing the port boundary
  Infrastructure/<Tech>/<Context>/         ← production adapters

tests/
  Support/InMemory/<Context>/              ← in-memory adapters used by tests
  Unit/Application/<Context>/              ← use-case tests against in-memory adapters
  Unit/Infrastructure/<Tech>/<Context>/    ← adapter integration tests against real infra
```

**Port naming is non-negotiable.** Ports follow Cockburn's "for-some-use-case" convention from the original 2005 paper: a port is named for what the application *uses* it for, not for what the technology behind it provides.

Every port interface name starts with `For`. The pattern is `For<Gerund><PluralDirectObject>`. See `rules/port-naming.md` for the full catalog.

| Port category | Pattern | Example |
|---|---|---|
| Repository — read | `ForFinding<Plural>` | `ForFindingClaims` |
| Repository — write | `ForStoring<Plural>` | `ForStoringClaims` |
| Reference lookup | `ForLookingUp<Plural>` | `ForLookingUpCountries` |
| Notifications | `ForSending<Subject>Notifications` | `ForSendingClaimNotifications` |
| External integration | `ForSyncing<Subject>With<System>` | `ForSyncingClaimsWithCrm` |
| Calculator | `ForCalculating<Subject>` | `ForCalculatingPayroll` |
| Event bus | `ForPublishingEvents` | — |
| Job dispatcher | `ForDispatchingJobs` | — |

Repositories **split** into read and write ports. A single adapter can implement both — but consumers only depend on the port they need. An Action that only reads asks for `ForFindingClaims`; an Action that writes asks for `ForStoringClaims`. The split shows up in the type signature, not just in convention.

Adapter class names stay **technology-prefixed** (`Eloquent<Subject>`, `InMemory<Subject>`, `Recording<Subject>`) — they describe what tech provides X, not what the application uses them for.

**DTOs only cross the port boundary.** Ports return immutable data, never framework models. The production adapter maps the model to the DTO; the in-memory adapter constructs DTOs directly. Application code never sees the framework's model layer.

### Phase 4.4 — Config and secrets

- **Configuration is read from config files; config files read environment variables. Application code never reads env directly.** This keeps the boundary in one place and makes tests trivial — override the config, don't fiddle with the process environment.
- **Secrets have no default. Features default off.** If a service is enabled, its secret must exist; if a flag is missing, the feature is dark.
- See `rules/config-not-env.md`.

### Phase 4.5 — Commit cadence inside implement

- **Atomic commits, separating structural changes from behavioral changes.** A refactor commit and a feature commit on the same diff hide each other.
- **Conventional commits.** `<type>(<scope>): <subject>`. Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. The diff says what; the subject explains why.
- **No AI attribution.** No co-authors. No "Generated with..." footer. The author is the human running the harness.
- See `rules/commits.md`.

### Phase 4.6 — Done (locally)

- All tests green at every tier you've touched.
- Refactoring complete — behaviour-preserving small steps, with tests after each one.
- No dead code, no commented-out blocks, no leftover debugging output.

This is *not* yet "ready for review." Verification is the next level.

### Rules that apply

- `rules/design-principles.md` — SOLID, Tell-Don't-Ask, early returns, KISS, YAGNI, DRY (rule of three).
- `rules/architecture.md` — ports & adapters, DTO boundary, where things go.
- `rules/port-naming.md` — the `For<UseCase>` naming catalog.
- `rules/testing.md` — Chicago TDD, NO MOCKS, fakes-over-mocks, framework fakes are mocks.
- `rules/tdd-workflow.md` — Red → Green → Refactor, the test-list convention.
- `rules/git-workflow.md` — trunk-based, branch naming, rebase-not-merge.
- `rules/commits.md` — conventional commits, no AI attribution.
- `rules/config-not-env.md` — env in config only, secrets no default, features off.
- `rules/feature-flags.md` — every flag has an expiry / removal ticket at birth.
- `rules/prohibited-patterns.md` — no `dd()`-style debug output, no raw SQL string interpolation, prefer collection idioms over imperative loops.
- `rules/task-runner.md` — always go through the task abstraction; never invoke the underlying tool directly.

---

## Level 5 — Verify: fresh evidence before declaring done

**Goal:** prove the work is finished before claiming it is.

### Preferences at this level

- **No completion claim without fresh verification evidence.** If you haven't run the check in this turn, you can't claim it passes. "Should pass" / "I think it works" / "the linter looked happy earlier" are not evidence.
- **Each claim has its own command.** Linter clean does not imply tests pass. Build succeeds doesn't imply linter clean.
- **Stale evidence doesn't count.** A test run from before the last edit is worthless. If anything changed since the last check, re-run.
- **Self-reported subagent success isn't evidence.** When a subagent says "done," check the diff yourself.

### The pre-commit gate

Run pre-commit checks immediately before every `git commit`. Every time. No exceptions for code changes. The only carve-out is a **docs-only change** — if the diff touches *only* prose (`*.md`, `*.txt`, `LICENSE`) with no executable code, configuration, or compose changes, skip pre-commit and commit directly. The moment the diff includes anything compilable, runnable, or interpreted, the full gate is back.

The gate is wired to the task runner — `task pre-commit` auto-detects scope and runs the right checks (lint, tests, type-check). See `rules/pre-commit-verification.md` and `rules/task-runner.md`.

### Browser verification for UI changes

When a change is user-facing, type-checking and tests verify code correctness, not feature correctness. After tests pass, drive the UI in a real browser — through Puppeteer / Playwright / equivalent — and confirm the golden path and the edge cases. If you can't test the UI, say so explicitly rather than claiming success.

### Subagents and parallel review

After implementation but before opening for human review, fan out review agents in parallel — each is read-only and independent. The set typically includes:

- **Functional** — logic errors, edge cases, requirements alignment.
- **Security** — OWASP-shaped checklist, access control, data exposure.
- **Risk** — blast radius, reversibility, migration safety.
- **Structural** — complexity, method/class size, architecture fit.
- **Deployment** — migrations, env vars, infrastructure, deploy order.

Combine findings into a single numbered list, ask which to address, then implement approved findings sequentially.

### Status transition

- **In Progress → In Review.** The agent owns this transition. It happens when local verification passes, refactoring is complete, and the PR has been opened.

### Rules that apply

- `rules/verification-before-completion.md` — no claims without fresh evidence.
- `rules/pre-commit-verification.md` — what to run, when, exceptions.
- `rules/security.md` — the pre-commit security checklist.
- `rules/observability.md` — what to log, what never to log.

---

## Level 6 — Review: the flywheel turns

**Goal:** address feedback in a way that makes the next change better, not just this one.

### Preferences at this level

- **The feedback protocol.** All feedback about code quality, patterns, or practices follows one loop:
    1. Update the appropriate rule file to capture, define, or refine the pattern.
    2. Reload the rule into context.
    3. Re-attempt the change using the updated guidance.

    This ensures the harness evolves with every review. A correction that's only applied in this PR will be forgotten by next week; a correction that's promoted to a rule shapes every future conversation. **This is the flywheel.**

- **Two streams of feedback.** PR thread comments and ticket comments are separate channels with separate handlers. PR comments get walked through the PR-review skill (inline replies on each thread). In-flight ticket comments get handled inline on the same card and PR. Shipped-card ticket comments spawn a follow-up sibling card via the capture skill — they never reopen the original.

- **The agent assigns the PR to the requesting user.** The author and the assignee are the same human — the agent never assigns to itself or to a third party. This puts the PR in the human's review queue automatically.

- **PR title and body discipline.** Title under 70 characters, prefixed with the card id in brackets. Body explains *why*, not *what* — the diff already says what. Test plan included for any user-facing change.

### Rules that apply

- `rules/commits.md` — PR conventions, title format, assignment.
- `rules/ticket-workflow.md` — `dev-review` / `dev-revise` / `dev-triage` / `dev-checkin` separation.

---

## Level 7 — Ship: squash, transition, tear down

**Goal:** land the change on trunk and prepare the environment for the next ticket.

### Preferences at this level

- **Squash-merge to trunk.** Every PR becomes one commit on the main line. The squash commit message is the PR title; the body is the PR description.
- **Status: In Review → In Staging.** Agent-owned. Happens immediately after the squash-merge succeeds.
- **Tear down the workspace.** Stop the worktree's container stack, remove the worktree, free the slot for the next ticket. Stale worktrees waste host resources and clutter the working tree.
- **Concurrency is bounded by host memory, not by ambition.** Each worktree's stack is ~1 GB resident. On a default Docker Desktop install (8 GB), the practical ceiling is 2–3 concurrent stacks before contention kicks in. See `rules/worktrees.md`.
- **Verify on staging before declaring shippable to production.** After the deploy webhook fires, drive the staging UI as the right role; capture screenshots; pass/fail verdict with evidence. This is what protects against "tests passed but the feature is broken."

### What doesn't happen

- The agent does *not* transition `In Staging → Done`. That's the production-release decision, and it belongs to the human.
- The parent Epic's status is *not* touched. Ever.

### Rules that apply

- `rules/git-workflow.md` — squash-merge, trunk releasability.
- `rules/ticket-workflow.md` — the merge skill, status ownership.
- `rules/worktrees.md` — teardown protocol, concurrency limits.

---

## Level 8 — Post-ship: the loop closes

**Goal:** handle feedback that arrives after the ship and keep the backlog honest.

### Preferences at this level

- **Shipped cards don't reopen.** A comment on a shipped card spawns a sibling follow-up via the capture skill. The original stays in its shipped state.
- **In-flight cards get inline revision.** A comment on an `In Progress` / `In Review` card is addressed on the same card and PR — no follow-up, no churn.
- **The check-in sweep.** Periodically scan cards with new comments since the last check; route by status. In Progress / In Review → revise. In Staging → triage. First run records a cursor without acting; subsequent runs act on everything since the cursor.
- **The user owns production release.** `In Staging → Done` is a human decision — when, whether, and on what cadence the staging artifact becomes the production artifact.

### Rules that apply

- `rules/ticket-workflow.md` — check-in / triage / revise routing.

---

## Cross-cutting concerns

### Discipline — the fifth pillar

The harness governs the agent; the agent learns from the code it reads. If the codebase contains bad patterns — inconsistent naming, anemic models, inline authorization checks, duplicated logic — the agent will replicate them, no matter how good the rules are.

This means:
- **Write all new code to harness standards.** The rules define the target; new code must hit it.
- **Refactor existing code when you touch it.** Leave it better than you found it. Small, behaviour-preserving transformations — not big-bang rewrites.
- **Delete dead code aggressively.** Unused code is worse than no code — it teaches the agent patterns nobody wants. Commented-out code, unused imports, stale feature flags, abandoned experiments — remove them.
- **The most-read code matters most.** Patterns in frequently-touched files propagate faster. Prioritise cleaning the code the agent sees most often.
- **Harness-health practices** — stale-rule checks, debt maps, periodic audits.

### Security — the shape of the checklist

A short, OWASP-shaped checklist that gates the pre-commit window. The full version lives in `rules/security.md`. Highlights:

- Every list/show endpoint is scoped at the data layer for non-privileged users.
- Response shapes (API resources) are audited for sensitive fields — anything `toArray()` exposes is the public contract.
- Never construct SQL or shell commands from user input without parameter binding.
- Webhook handlers verify signatures.
- New features default off via flags; secrets have no default.
- Audit-trail events fire on sensitive operations (auth, payments, role changes, status transitions).
- Outbound URLs come from config, never from user input.

### Observability — what to log, what never to log

The full version is in `rules/observability.md`. The iron law: **no PII or secrets in logs, metrics, or traces.** Sensitive in the database means sensitive in the log line. Mask, hash, or omit.

Log boundary crossings, decision points where a value depends on data, errors with context, and rare-but-important events. Don't log per-iteration loop bodies, full request/response bodies by default, or stack traces for expected control flow.

### Feature flags — every flag has an expiry

The full version is in `rules/feature-flags.md`. The iron law: **every flag has a lifecycle end-date or removal ticket at birth.** A flag added without a plan to remove it is a permanent branch in the codebase.

Release flags and experiment flags are temporary and must be removed. Kill-switches, ops tunables, and permission flags are permanent configuration. Tagging the difference at creation time decides whether you'll ever notice the flag again.

### Dependencies — the smallest tree that works

The full version is in `rules/dependencies.md`. The iron laws: **no unpinned dependencies in manifests**, and **no dependency added without justification in the commit**. A new dependency is a permanent obligation — say *why this dep, why not write it, why not vendor*.

### Containerisation — one image, every command

The full version is in `rules/task-runner.md`. Development runs through a containerised environment so "works on my machine" reduces to one machine: the container. Every command — tests, lint, builds, code generation — runs through a single task abstraction (`task <verb>`). Agents never invoke the underlying tool directly. If the task target doesn't exist or isn't flexible enough, add it or extend it.

---

## How to adopt this in a new project

1. **Copy `CLAUDE.md` and `HARNESS.md`** to the repository root. Edit `CLAUDE.md` to reflect the project's tech stack and growth direction.
2. **Copy `rules/`** under `.claude/rules/` (or your harness's equivalent). Trim rules that don't apply to your stack; keep the iron laws.
3. **Wire the task runner.** Stand up `task <verb>` targets for at minimum: `setup`, `up`, `down`, `lint`, `test`, `pre-commit`. Everything else accretes.
4. **Pick a starting mode.** Default to paired; promote to solo once the team trusts the harness; reach for autopilot only when the task is bounded and the verification gate is robust.
5. **Start the flywheel.** Every review that surfaces a pattern updates a rule file. After two months, the rules will look different from this distillation — because they'll match your project, not the original one.

The harness is not a snapshot. It's a flywheel; this README captures one rotation.
