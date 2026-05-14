# Task Runner — the one entry point

Every dev command goes through a single task abstraction. Pick one (`make`, `task`, `just`, `npm scripts`, `mise tasks`, a shell script catalog — whatever fits your stack) and route everything through it.

## IRON LAW

**EVERY DEV COMMAND GOES THROUGH THE TASK RUNNER. NEVER INVOKE THE UNDERLYING TOOL DIRECTLY.**

Never run `npm`, `npx`, `php`, `php artisan`, `pytest`, `eslint`, `pint`, `vitest`, `cargo`, etc. directly against the codebase. Always go through the task target.

If no appropriate target exists, **create one**. If an existing target isn't flexible enough, **add `ARGS=` support** (or its equivalent). Coreutils (`ls`, `grep`, `tail`, `git`, etc.) are fine to run directly.

## Why this matters

- **One source of truth.** The same command works on every machine, every CI runner, every worktree.
- **No "works on my machine."** The task runner shells into the same container the test suite uses.
- **Agents don't drift.** An agent that knows `task test` doesn't need to know `pytest -xvs --tb=short`. The flags live in the task definition; the call site stays stable.
- **CI parity.** CI runs the same `task test` the developer runs locally. No "but it passed in CI" mismatches.

## Containerised by default

Development runs inside a container (Docker Compose, devcontainer, dagger, etc). The task runner shells into the container for every command that touches the codebase. This collapses "works on my machine" to one machine: the container.

Common targets:

```
task                  # show all available tasks (default)
task help             # show all available tasks
task setup            # full first-time setup (build, up, install, migrate, assets)
task build            # build container images
task up               # start all containers
task down             # stop all containers
task install          # install dependencies
task lint             # all code-quality checks (formatter + linter + type-check)
task lint-fix         # auto-fix what's auto-fixable
task test             # full test suite
task test-fast        # fast tier only (no real infra)
task test-frontend    # frontend tests only
task test-backend     # backend tests only
task pre-commit       # the pre-commit gate
task migrate          # apply schema changes
task fresh            # fresh migrate + seed
task shell            # bash into the app container
task logs             # tail container logs
task assets           # build frontend assets
task watch            # watch mode for assets
```

## Test-suite specifics

- **Tiered runs.** `task test-fast` runs the use-case tier (no real infrastructure) — milliseconds. `task test` runs everything. Use the fast tier during iteration; reserve the full suite for the final pre-commit check.
- **Concurrent runs are constrained by shared resources.** If the integration tier shares a single database, only one such run can be in flight at a time per DB. Multiple fast-tier runs at the same time are fine — no shared state.
- **Capture output with `tee`** to a gitignored directory so failures can be inspected without re-running:

    ```
    mkdir -p .test-output
    task test 2>&1 | tee .test-output/test.log
    ```

## When to add a target

Add a target the first time you would otherwise invoke the underlying tool directly. The boundary between "casual one-off" and "this needs a task target" is: did you run it twice? Add the target.

When a target needs flexibility, add `ARGS=` support:

```
# Make example
test:
	@docker compose exec app pytest $(ARGS)

# Usage
task test ARGS="--filter=ThingTest"
```

## CI/CD

All CI/CD pipelines invoke the same `task` targets the developer uses locally. No bespoke CI scripts that duplicate the local logic — the task runner is the contract.
