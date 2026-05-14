# Ticket Workflow — Singular Skills

Every change goes through a ticket, and every ticket-driven change uses one of the segmented skills below. There is no orchestrator that loops over an Epic and dispatches parallel implementers — implementation is **always** singular: one ticket → one PR.

## Skill catalog

| Step | Skill | What it does |
|---|---|---|
| Capture (ad-hoc) | `/dev-capture` | Create one Task or Bug. Lands on backlog; asks whether to promote to the board. |
| Plan (Epic) | `/dev-plan <EPIC>` | Decompose an Epic into phases/steps and create child cards with `blocks` / `blocked by` links. Does not implement. |
| Choose | `/dev-choose` | Pick the next card off `To Do`, ranked by priority, blocking dependencies, and age. Read-only recommender. |
| Refine | `/dev-refine <KEY>` | Score a card against a quality checklist; propose edits; apply after approval. |
| Implement | `/dev-implement <KEY>` | One card → one branch → one PR. Owns `To Do → In Progress` at kickoff and `In Progress → In Review` at done. Branches internally on `Issue type: Bug`. |
| Review (PR) | `/dev-review` | Walk open PR review comments; propose fixes; reply on each thread. |
| Revise (in-flight) | `/dev-revise <KEY>` | Address comments on `In Progress` / `In Review` cards inline — same card, same PR. No follow-up. |
| Triage (shipped) | `/dev-triage <KEY>` | Walk comments on `In Staging` cards; spin follow-up scope as a sibling via `/dev-capture`. |
| Check-in | `/dev-checkin` | Sweep cards with new comments since last run; route by status (revise for in-flight, triage for shipped). First run records a cursor only. |
| Merge | `/dev-merge` | Squash-merge the PR; transition `In Review → In Staging`; tear down the worktree's container stack and the worktree itself. |
| Verify (demo) | `/dev-verify [KEY]` | Drive the staging UI via Puppeteer / Playwright as the right role; capture screenshots / console; pass/fail verdict with evidence. Run after deploy, before any `In Staging → Done` decision. |

## End-to-end flow

```
User             Skill           Ticket           PR           Environment
 │
 │ rough idea
 ▼
 (optional /brainstorm → spec doc)
 │
 ▼ /dev-capture (or /dev-plan for an Epic)
                 ─────▶  Backlog
 (optional /dev-refine)
 ▼ /dev-choose
                 ─────▶  To Do
 ▼ /dev-implement (kickoff)
                 ─────▶  In Progress
                                          ─────▶  Branch + TDD + open PR
                                          ─────▶  PR open
 ▼ tests pass; push; ready
                 ─────▶  In Review
                                          (loop while comments arrive)
                                          PR comments → /dev-review (inline replies)
                                          Ticket comments → /dev-revise (same PR)
 ▼ /dev-merge (squash)
                                          ─────▶  PR squash-merged
                 ─────▶  In Staging
                                                              ─────▶  staging deploy
 ▼ /dev-verify (smoke test on staging)
                                          (optional shipped-card follow-up)
                                          Ticket comments → /dev-triage → /dev-capture sibling
 User
 │ production release decision
 ▼
                 ─────▶  Done
                                                              ─────▶  production deploy
```

`/dev-checkin` is the periodic sweeper that doesn't appear in the happy path — it scans cards with new comments since the last run and routes them: `In Progress` / `In Review` → `/dev-revise`; `In Staging` → `/dev-triage`.

## Common flows

- **Ad-hoc change** → `/dev-capture` (lands on backlog) → `/dev-choose` (when ready) → `/dev-implement <KEY>` → `/dev-review` / `/dev-revise` → `/dev-merge` → `/dev-verify <KEY>`.
- **Existing card** → optional `/dev-refine <KEY>` → `/dev-implement <KEY>` → `/dev-merge` → `/dev-verify <KEY>`.
- **Epic** → `/dev-plan <EPIC>` → `/dev-implement <KEY>` per child → `/dev-merge` per child → `/dev-verify <KEY>` per child after deploy. Parallelism comes from `git worktree`s.
- **Periodic** → `/dev-checkin` to sweep new ticket comments and route them by status.

## Status transitions

| Transition | Owner | Skill |
|---|---|---|
| `To Do → In Progress` | agent | `/dev-implement` (kickoff) |
| `In Progress → In Review` | agent | `/dev-implement` (done) |
| `In Review → In Staging` | agent | `/dev-merge` (after squash-merge) |
| `In Staging → Done` | **user** | none — production release decision |

The parent Epic / parent card status is **never** touched by any skill.

## Bug vs not-bug

The ticket's `Issue type` field drives the branching inside `/dev-implement`. `Bug` flips on bug mode:

- **Replicate → Evidence → Diagnose** before any fix.
- `fix:` commit prefix.
- `fix/<KEY>-<slug>` branch.
- *No fixes without root cause* iron law.

Anything else uses the not-bug path with a contextual conventional-commit type.

## Backlog vs board

- `/dev-capture` lands cards on the **backlog** by default and asks whether to promote.
- `/dev-choose` picks the next card off **`To Do`**, regardless of board location.

## Analysis cards

When a planning step requires analysis (an inventory, a survey, a research report), the output gets **appended to the parent Epic's description** — not saved as a separate doc file, not posted as a comment. The Epic description is the canonical place for "what we learned while planning."

Don't file a separate upfront "analysis" gate card whose only output is a list. Bake the inventory into each child card's description instead.
