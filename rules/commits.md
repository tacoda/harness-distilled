# Commits & Pull Requests

## IRON LAWS

**NO CO-AUTHORS. NO AI ATTRIBUTION.**

Commit messages, PR descriptions, and ticket descriptions do not mention Claude, an AI agent, or any tool used to author the change. The author is the human running the harness.

**NO COMMITS WITH FAILING PRE-COMMIT CHECKS.**

For code changes, lint and tests must pass in this turn before `git commit`. CI is a backstop, not a substitute. See `pre-commit-verification.md`.

**Docs-only exception.** When the staged diff touches *only* prose files (`*.md`, `*.txt`, `LICENSE`) with no executable code, configuration, or compose changes, skip pre-commit and commit directly. The moment the diff includes anything compilable, runnable, or interpreted, the full gate is back.

## GOLDEN RULES

- **One logical change per commit.** A reviewer should be able to read the diff in one sitting and explain it back.
- **Structural changes separated from behavioural changes.** A refactor commit and a feature commit on the same diff hide each other.
- **Commit messages explain *why*, not *what*.** The diff already says what.

## Conventional Commits

Format: `<type>(<scope>): <subject>`

Common types:
- `feat` — new feature
- `fix` — bug fix
- `refactor` — behaviour-preserving structural change
- `test` — adding or improving tests
- `docs` — documentation only
- `chore` — tooling, dependencies, non-code changes

## Pull Requests

- Title is short (under 70 characters, including the ticket prefix); details go in the body.
- **Prefix the title with the ticket id in brackets.** Format: `[<ID>] <type>(<scope>): <subject>` — e.g. `[PORT-1234] fix(claims): accept decimal bonus values`. The bracketed id counts toward the 70-char limit. Large sweeps and other no-ticket work omit the bracket.
- Body links to the ticket and explains the *why*.
- Include a test plan when the change touches user-facing behaviour.
- **Assign the PR to the requesting user.** When creating a PR (`gh pr create`), pass `--assignee @me` so it shows up in the user's review queue. Author and assignee are the same human — never the agent, never a third party.

## Ticket status transitions owned by the agent

| Transition | Skill |
|---|---|
| `To Do → In Progress` | implement (kickoff) |
| `In Progress → In Review` | implement (done) |
| `In Review → In Staging` | merge (after squash) |
| `In Staging → Done` | **user** — production release decision |

The parent Epic / parent card status is **never** touched by any skill.

## Safety protocol

- Never update git config.
- Never run destructive git commands (`push --force`, `reset --hard`, `checkout .`, `clean -f`, `branch -D`) unless explicitly requested.
- Never skip hooks (`--no-verify`, `--no-gpg-sign`) unless explicitly requested.
- Never force-push to `main` / `master`.
- Always create NEW commits rather than amending, unless the user explicitly asks for `git amend`. A pre-commit hook failure means the commit didn't happen — `--amend` would modify the previous commit and may destroy work.
- When staging files, prefer adding specific files by name over `git add -A` / `git add .` — those can accidentally include sensitive files (.env, credentials) or large binaries.
- **Only commit when explicitly asked.** Don't be proactive about commits.
