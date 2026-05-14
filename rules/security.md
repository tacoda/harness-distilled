# Security

This is an **OWASP Top 10 (2021) shaped** checklist. Use it as a gate whenever a change touches **auth, role checks, queries, file I/O, external calls, or response shapes** — those are the surfaces where vulnerabilities actually appear.

## When to apply

Trigger a security pass when a change:

- Adds or modifies a route, controller, middleware, or policy.
- Touches user identity, payment, or auth data.
- Adds a field to an API resource / serializer.
- Writes raw SQL, executes shell commands, or builds file paths from input.
- Calls an external service.
- Adds an env variable or reads a secret.
- Adds an upload, download, or storage operation.

## A01 — Broken Access Control & Data Scoping

The most common bug class. Every list/show endpoint must be **tenant-scoped** for non-privileged users.

- Use Policies / authorization rules — never inline role-string comparisons. Call helper predicates on the actor (`user.isAdmin()`, `user.canManage(thing)`), not `user.role.name === 'X'`.
- Tenant scoping happens **at the data layer**, not in the controller. A controller that forgets to scope is a defect waiting; a repository that always scopes is a guarantee.
- For mass-assignable updates, use input whitelisting (`request.only([...])`). Never pass the full request to `update()`.
- Authorise at the boundary: `authorise('view', thing)` or `abortUnless(thing.belongsToUser(user), 403)`. Do not pull state out of the model and decide in the controller.

## A02 — Data Exposure in Responses

API resources are the JSON contract. **Anything in `toArray()` is exposed.**

- Never return raw framework models — always wrap in a resource / serializer.
- Audit resource fields for sensitive columns: passwords, tokens, OTP secrets, internal IDs, verification timestamps, OCR raw text. Gate sensitive fields with conditional include and a private predicate.
- For aggregate/dashboard responses, confirm counts and lists are scoped.
- For SPA bootstrap (`window.__INITIAL_STATE__`), echo only the user object and CSRF token. Never echo secrets, API keys, or feature flags that reveal infrastructure.
- Error responses must not leak internals. In production, debug mode off.

## A03 — Injection

- **SQL**: use the ORM or query builder with parameter bindings. If raw SQL is unavoidable, always use parameter bindings (`['id' => $id]`) — never string interpolation.
- **OS commands**: avoid `exec`, `shell_exec`, `proc_open`, and backticks. If unavoidable, escape every argument; never interpolate user input.
- **File paths**: never concatenate user input into storage paths. Use the storage layer's path generators.
- **HTML**: the templating engine should escape by default. Avoid raw-HTML injection (`dangerouslySetInnerHTML`, `{!! !!}`); if required, sanitise with a vetted library.
- **CSRF**: handled by middleware. Do not disable CSRF on routes that mutate state.

## A04 — Insecure Design

- Features are **off by default** via env flags. Never ship a new integration enabled by default.
- Permission middleware lives in the controller constructor or route definition, not scattered across handlers.
- Respect middleware order (`['auth', 'verified', 'onboarding', '2fa']` or equivalent). Reordering or skipping is a security change — call it out.
- Test/debug endpoints MUST `abort(404)` in production **at the handler**, not just the route file. Document the gate in a class-level doc comment.

## A05 — Security Misconfiguration

- **Production-facing API endpoints serve all environments.** Never use `app.environment()` to gate a production-facing API route — use role/policy authorisation. The only exception is endpoints that would be a security hole in production (test helpers, debugging backdoors); gate the handler itself.
- Never read env variables outside config files. See `config-not-env.md`.
- Storage uploads land in public-readable paths if not gated. Filename hashing is **obfuscation, not access control**. Downloads must go through a controller that enforces a policy check.
- CORS, session cookies, and stateful-domain lists are environment-sensitive. Changes to these need a security review.

## A06 — Vulnerable & Outdated Components

- Dependency scanning watches manifests. Do not pin around CVEs without a tracking ticket.
- Avoid adding new top-level dependencies for one-off needs. Prefer existing libraries.

## A07 — Identification & Authentication

- All auth flows go through framework primitives. Do not roll new password, OTP, or session logic.
- 2FA enforcement lives in middleware. Routes that mutate sensitive resources belong inside the `two-factor` middleware group.
- Password hashing rounds are reduced in tests for speed; production uses defaults. Never lower production rounds.
- Soft-deleted users: relationships should use `withTrashed()` so historical data survives deactivation. A deactivated user must not regain access — verify on any auth change.

## A08 — Software & Data Integrity

- Webhook handlers MUST verify signatures. Never trust a webhook payload without verification.
- Domain events drive audit trails. Mutating sensitive state without firing the corresponding event breaks the audit log.
- Migrations affecting financial fields need a paired data-integrity check — do not silently drop or recast columns.

## A09 — Logging & Monitoring Failures

- Audit events exist for sensitive operations — use them. If you add a new sensitive operation (role change, payment update, status transition), add an audit event.
- Never log secrets, full request bodies, document contents, or decrypted PII. Logged stack traces in production must not include the full request payload.
- Operational webhook notifications (Slack/Teams) are for ops visibility, not for security alerts and not for sensitive data.

## A10 — Server-Side Request Forgery (SSRF)

- Outbound URLs come from `config()` values backed by env vars — **never from user input**.
- If a feature requires fetching a user-supplied URL (avatar import, document URL), validate the scheme (`https` only), resolve the hostname, and reject internal/private IP ranges before fetching.
- Webhook callback URLs registered with external services should be in config, not generated from request data.

## Pre-Commit Security Checklist

Quick scan before committing — if any answer is "I'm not sure", run a security audit on the diff:

- [ ] New route? Confirmed it's behind `auth`, `verified`, and the right role/permission middleware.
- [ ] New resource field? Confirmed it doesn't expose secrets or unscoped data.
- [ ] New query? Confirmed it's tenant-scoped (or admin-only by policy).
- [ ] New env variable? Wrapped in a config entry; secrets have no default, features default off.
- [ ] New file upload/download? Filename validated, MIME checked, download gated by policy.
- [ ] New external call? URL from config, signature verified on inbound webhooks.
- [ ] Touched auth, 2FA, or password flow? Used framework primitives only; audit event fired.
