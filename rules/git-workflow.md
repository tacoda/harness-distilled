# Git Workflow

**Continuous delivery on trunk-based development**: small, short-lived branches that merge into `main` continuously. `origin/main` is the single source of truth — always.

## Rules

- **Branch from `origin/main`.** Run `git fetch origin main` before creating a branch. Never base a branch on a stale local `main` or on another feature branch.
- **Rebase, don't merge.** When a branch falls behind `origin/main`, rebase to keep history linear. Merge commits from `main` into a feature branch are not allowed.
- **Short-lived branches.** Open a PR as soon as there's something reviewable. Close it (merge or abandon) quickly. No long-lived integration branches.
- **`origin/main` over local `main`.** Always rebase against `origin/main`, not local `main`, since local can be stale.
- **`main` stays releasable.** Use feature flags to decouple deploy from release.

## Branch Naming

Format: `<ID>/<short-slug>`

- The ticket id is the prefix, separated from the slug by a slash.
- Slug is kebab-case, short, describes the change (not the ticket title verbatim).
- Examples: `PORT-1234/fix-claim-decimal-input`, `PORT-987/add-employer-dashboard-api`.

Exemption: large structural sweeps and other no-ticket work may use a descriptive slug without a prefix. Every other branch carries the id.

## Concurrent PR race condition

When another PR merges while one of your PRs is in flight, the in-flight branch needs a rebase. **Always ask before rebasing** — rebasing and force-pushing while the user (or another agent) is also working on the same branch causes lost work and force-push collisions.

**Ask before:**
- Rebasing any open PR branch — confirm the user isn't mid-edit.
- Force-pushing (including `--force-with-lease`) when more than one PR is in flight — confirm the order.
- Touching a branch that was force-pushed in the last few minutes.

The default workflow for a stale PR is `git fetch origin main && git rebase origin/main && git push --force-with-lease`, but never assume; confirm scope first when multiple PRs are open.

## Merge strategy

**Squash-merge.** Every PR becomes one commit on `main`. The squash commit message is the PR title; the body is the PR description.

## Never

- Force-push to `main`.
- Bypass pre-commit hooks (`--no-verify`) without explicit user instruction.
- `git reset --hard` on a shared branch.
- `git clean -f` without confirmation.
