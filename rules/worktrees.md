# Worktrees

Concurrent work uses **git worktrees** — separate checkouts sharing one `.git` directory, with their own files, branch, and container stack. Each worktree is an isolated workspace, used and torn down with the branch it serves.

## Setting up a worktree

From the main checkout:

```
git worktree add .claude/worktrees/<name> -b <branch>
cd .claude/worktrees/<name>
task up        # bring the container stack up; allocate a port slot
task install   # install dependencies for this checkout
```

A bootstrap script (`worktree-init.sh` or equivalent) should handle:

1. **App keys / secrets seeding** — generate or copy whatever the framework requires (`APP_KEY`, JWT secret, etc) if `.env` is missing them. Idempotent.
2. **Port-slot allocation.** Pick the lowest free slot 1–9; write the matching port overrides (`FORWARD_*_PORT`, network name, public URL, stateful-domain list) into `.env`.
3. **Asset build** if the framework requires one to serve any page (e.g., Vite manifest).

In the main checkout, the bootstrap is a no-op for slot allocation (slot 0 uses defaults), but the secret-seeding step still runs whenever `.env` is empty.

## Port-slot table

The default checkout is **slot 0**; worktrees get slots 1–9. The pattern is: `BASE + N` for every host port the stack binds.

| Slot | NGINX | Asset bundler | DB | Redis | Network |
|---|---|---|---|---|---|
| **0** (main) | 8000 | 5173 | 3306 | 6379 | `<project>` |
| 1 | 8001 | 5174 | 3307 | 6380 | `<project>-1` |
| 2 | 8002 | 5175 | 3308 | 6381 | `<project>-2` |
| ... | ... | ... | ... | ... | ... |
| 9 | 8009 | 5182 | 3315 | 6388 | `<project>-9` |

## Slot N `.env` overrides

```
FORWARD_NGINX_PORT=<8000+N>
FORWARD_VITE_PORT=<5173+N>
FORWARD_DB_PORT=<3306+N>
FORWARD_REDIS_PORT=<6379+N>
COMPOSE_NETWORK=<project>-<N>

APP_URL=http://localhost:<8000+N>
SANCTUM_STATEFUL_DOMAINS=localhost,localhost:<8000+N>,127.0.0.1
```

The `APP_URL` and stateful-domain updates are required if your SPA uses CSRF cookies — the auth layer will reject requests if the origin isn't in the stateful list.

## Why separate networks

Host ports bind to the host machine — different Docker networks do **not** prevent port collisions; the `FORWARD_*` variables handle that. Separate networks (`COMPOSE_NETWORK`) prevent containers from different worktrees resolving each other by service name (e.g., worktree 2's app resolving `mysql` to worktree 1's database).

## Parallel sub-agents

When delegating to multiple sub-agents with `isolation: "worktree"`, each agent's `task up` calls the bootstrap script automatically and claims the lowest free slot. Agents don't coordinate slot numbers explicitly. The slot-detection script scans existing `.env` files and running container ports, so concurrent `task up` calls converge on different slots.

## Concurrency limits

Each worktree's stack is ~1 GB resident. On a default Docker Desktop install (8 GB), the practical limit is **2–3 concurrent stacks** before contention causes OOM-kills in memory-hungry tools (static analysers, type-checkers).

Symptom: an analyzer mid-scan exits with signal 9 (SIGKILL), or the test suite fails with thousands of unrelated errors sourced from the app container OOMing during boot.

Mitigations:

- Don't dispatch more than ~3 parallel sub-agents that each need their own stack.
- Use **diff-scoped static analysis** in sub-agent worktrees (`task lint-diff` or `task lint FILES="..."`) instead of full-tree analysis. Peak memory drops several-fold. Trade-off: doesn't catch issues in unchanged files; the main checkout still runs full lint before merge, and CI runs full lint on every PR.
- Tear down worktrees whose tests have finished — even before their PR merges — to free the slot.
- For one-off quality runs on a branch, prefer running it in the **finished agent's worktree** (containers up and warm) rather than spinning up a fifth stack.
- If contention is unavoidable, kill background runs of memory-hungry tools before adding another stack.
- If 3+ concurrent worktrees is routine, bump Docker Desktop memory in Settings → Resources → Memory.

## Tearing down

When a worktree's branch has been merged (or abandoned), tear it down. Stale worktrees waste a port slot, eat disk, and clutter the working tree.

```
cd .claude/worktrees/<name>
task down                                       # stop this worktree's containers
cd -
git worktree remove .claude/worktrees/<name>    # remove the directory
git branch -d <branch>                          # delete the local branch
```

**When to do it:**

- **Per branch** — as soon as a PR merges, remove the corresponding worktree. The branch is now in `main`; the worktree is dead weight.
- **End of session** — sweep all `.claude/worktrees/*/` whose branches have landed or been abandoned.
- **A worktree fails `task up`** with `port is already allocated` despite the slot table looking free — chase the orphan. Either another worktree is holding the slot, or a stale stack survived.

The default checkout is never torn down — it's slot 0 and the canonical workspace.
