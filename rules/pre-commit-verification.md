# Pre-Commit Verification

**Run pre-commit checks immediately before `git commit` — every time, no exceptions for code changes.** Use the task runner to auto-detect scope and run the right checks. Checks that ran earlier in a task do not count if any code has changed since.

The single exception is **docs-only changes** — if the diff touches *only* prose files (`*.md`, `*.txt`, `LICENSE`) with no executable code, configuration, or compose changes, skip pre-commit and commit directly. None of the lint/test surfaces apply to markdown. The moment the diff includes anything compilable, runnable, or interpreted, the full gate is back.

## Always run for code changes

(With no code edits between the last check and the commit.)

1. **Code quality**: `task lint` — all checks must pass. If a formatter has a fix mode, run it (`task lint-fix` or similar), then re-run `task lint`.

## Run based on what changed

| Change scope | Checks | Notes |
|---|---|---|
| Docs only (`*.md` / `*.txt` / `LICENSE`) | none | Skip pre-commit and commit directly |
| Frontend only | `task test-frontend` | No backend tests needed |
| Backend only | `task test-backend` | No frontend tests needed |
| Both | `task test-frontend` and `task test-backend` (run in parallel) | |
| Visual/UI changes | Browser verification through Puppeteer / Playwright | Start dev server first |
| Base smoke-test behaviour | `task e2e` | Ask before running |

Fix any failures before proceeding. **Do not rely on CI to catch failures** — CI is a backstop, not a substitute for running the checks locally. CI still runs on docs-only PRs but typically as a no-op.

## Pre-commit order

`task lint` → `task test-frontend` → `task test-backend`. Each completes before the next.

## Capture output

Always pipe test commands through `tee` to a gitignored directory so failures can be inspected without re-running the suite:

```
mkdir -p .test-output
task test 2>&1 | tee .test-output/test.log
task lint 2>&1 | tee .test-output/lint.log
```

The `.test-output/` directory belongs in `.gitignore`. Always use this pattern instead of bare `task test`.

## Test-suite hygiene

- **Run `task test` exactly once** as a final check before commit. Do not re-run to "confirm" results.
- Use targeted runs (`task test ARGS="--filter=ThingTest"`) during iteration; reserve the full suite for the final check.
- The fast test tier (use-case, no real infrastructure) can be run as often as you like.
