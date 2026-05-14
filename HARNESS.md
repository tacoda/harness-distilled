# HARNESS.md

The harness is the system that lets an AI coding agent produce correct, high-quality output consistently. It has **five pillars**: four that the agent works through, plus the discipline that holds them together.

## Pillars at a glance

| Pillar | What it does |
|---|---|
| **Guidance** | `CLAUDE.md`, `HARNESS.md`, and `rules/*.md` — what to write before writing |
| **Guardrails** | Task-runner targets (`task lint`, `task test`) — checks the agent runs and won't bypass |
| **Workflows** | Agents, skills, commands — institutional knowledge as runnable procedures |
| **Flywheel** | Reviews update rules; rules shape the next conversation |
| **Discipline** | Practices that keep the others fresh — debt maps, boy-scout rule, harness health |

```
        ┌──────────────────────────────────────────┐
        │              FLYWHEEL                    │
        │  reviewer feedback → rule update → next  │
        │  conversation starts with the new rule   │
        └─────────────────┬────────────────────────┘
                          │
              ┌───────────▼────────────┐
              │       GUIDANCE         │
              │  CLAUDE.md / HARNESS / │
              │       rules/*.md       │
              └───────────┬────────────┘
                          │
              ┌───────────▼────────────┐
              │       WORKFLOWS        │
              │ agents · skills · cmds │
              └───────────┬────────────┘
                          │
              ┌───────────▼────────────┐
              │      GUARDRAILS        │
              │  task lint · task test │
              └───────────┬────────────┘
                          │
              ┌───────────▼────────────┐
              │       CODEBASE         │
              │     (discipline)       │
              └────────────────────────┘
```

---

## 1. Guidance

**What:** the prose the agent reads before writing a single line. Project context, design principles, security expectations, commit rules — everything that shapes *what to write* before it gets written.

**Includes:**
- `CLAUDE.md` — project context, layout, commands, change-approval flow.
- `HARNESS.md` — this file. The canonical definition of the pillars; the rest of the harness points back to it.
- `rules/*.md` — behavioural rules. Some always-loaded, some path-scoped (auto-load only when touching matching files).

**Interacts with:**
- **Flywheel** updates Guidance every time a review surfaces a pattern.
- **Workflows** read Guidance to decide what the agent should produce.

## 2. Guardrails

**What:** the automated checks the agent runs and refuses to bypass. Lint, type-check, tests — anything a machine can verify mechanically.

**Includes:**
- `task lint`, `task test`, `task test-fast` and the targets they wrap.
- Pre-commit verification.
- CI as a backstop, not a substitute.

**Interacts with:**
- **Workflows** run Guardrails before every commit.
- Guardrail failures **trigger fixes** in Workflows.
- Guardrail outcomes **inform reviews** in the Flywheel — a check that keeps catching the same issue is a candidate for a new rule.

## 3. Workflows

**What:** institutional knowledge encoded as runnable procedures. The agent invokes a workflow rather than reinventing a process every time.

**Includes:**
- **Agents** — isolated, often read-only analyses (review-functional, review-security, review-risk, review-structural, review-deployment, refactor-changes, ci-diagnose).
- **Commands / slash-commands** — single-step utilities (pre-commit verification).
- **Skills** — multi-phase workflows. The ticket-driven flow is segmented into singular skills: capture, plan, choose, refine, implement, review, revise, triage, check-in, merge, verify. See `rules/ticket-workflow.md`.

**Interacts with:**
- Reads **Guidance** to decide what to produce.
- Runs **Guardrails** before declaring done.
- Reads from and writes to the **Codebase**.

## 4. Flywheel

**What:** the feedback loop that turns one-off reviews into permanent shifts in agent behaviour. The flywheel is what makes the harness compound over time.

**Process:**
1. Reviewer gives feedback (a comment, a `/learn` invocation, a CI failure pattern).
2. Update the relevant rule file in `rules/`.
3. Reload it and re-apply. Next conversation starts with the new rule.

**Interacts with:**
- Driven by **Guardrail** outcomes and human review findings.
- Output: improved **Guidance** that shapes every future Workflow run.

## 5. Discipline

**What:** the practices that keep the other four fresh. The harness is only as strong as the code it governs and the rules it carries — both decay without active maintenance.

The harness guides the agent, but the agent learns from the code it reads. If the codebase contains bad patterns — inconsistent naming, anemic models, inline authorization checks, duplicated logic — the agent will replicate them, no matter how good the rules are.

This means:
- **Write all new code to harness standards.** The rules define the target; new code must hit it.
- **Refactor existing code when you touch it.** Leave it better than you found it. Small, behaviour-preserving transformations — not big-bang rewrites.
- **Delete dead code aggressively.** Unused code is worse than no code — it teaches the agent patterns nobody wants. Commented-out code, unused imports, stale feature flags, abandoned experiments — remove them.
- **The most-read code matters most.** Patterns in frequently-touched files propagate faster. Prioritise cleaning the code the agent sees most often.
- **Harness-health practices** — stale-rule checks, debt maps, periodic audits.

**Interacts with:**
- Governs the **Codebase** that all other pillars touch.
- Without it, rules go stale, workflows accumulate cruft, and the agent drifts back to whatever pattern it last saw most often.

---

## Operating modes

The same harness runs at three speeds. See `rules/agent-modes.md`.

- **Paired (default).** Pair-programming cadence; ask for feedback at each phase boundary.
- **Solo.** Iterate independently; stop and report on ambiguity, conflict, inscrutable failures, or non-trivial choices.
- **Autopilot.** Iterate end-to-end; surface every assumption in a structured log at the end.

All modes preserve plan-first behaviour, scaffolding safety (never silently overwrite), and human ownership of commits and pushes.
