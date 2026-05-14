# Growth Direction — Legacy vs Growth Path

Most non-trivial codebases have **two paths** during an incremental architecture migration:

| Path | What it is | Status |
|---|---|---|
| **Legacy** | The original architecture | Bug fixes only |
| **Growth** | The target architecture | All new features |

This rule makes the boundary explicit so agents don't accidentally extend the legacy path with new feature work.

## How to identify each path

Specifics depend on the project. Typical signals:

- **Legacy**: server-rendered HTML, monolithic controllers, ORM models leaked into views.
- **Growth**: API controllers + thin clients (SPA, mobile), ports-and-adapters Actions, DTOs at the boundary.

The `CLAUDE.md` file should name both paths explicitly with a layout table.

## Scoping rules

**Bug fix in a legacy-only domain?** → Fix in the legacy code. Follow existing patterns. Don't migrate as a side effect.

**Bug fix in a migrated domain?** → Fix in the growth-path code.

**New feature in a legacy-only domain?** → Build the API endpoint and growth-path UI. Do not add to legacy controllers.

**New feature in a migrated domain?** → Build in the growth-path component.

**Migrating a domain?** Follow this sequence:

1. Extract business logic from the legacy controller into Action classes.
2. Add ports for any persistence/integration the Action needs.
3. Build the API controller that delegates to the Action.
4. Create the resource/serializer for the response.
5. Build the growth-path UI consuming the API.
6. Add tests at every layer.

## Pruning legacy after migration

Once a path is **fully migrated** (its users unconditionally redirected to the growth path in every environment), legacy tests and controller branches that served only that path become eligible for removal. Until a user-class is fully migrated, its legacy path is production behaviour — do not prune.

The role × environment → growth-path access decision should be formalised as a small state machine (see your project's specific rule, e.g. a "spa-role-lifecycle" doc). The states are something like:

| Stage | Growth-path access | Default landing | Banner |
|---|---|---|---|
| **Todo** | Denied in every env | Legacy | None |
| **Dev** | Allowed in `local` only | Legacy | Preview |
| **Staging** | Allowed in `local` + `staging` | Legacy | Preview |
| **Production** | Allowed in every env | Legacy (opt-in via banner) | "New Experience" |
| **Migrated** | Forced via redirect in every env | Growth path | None |

A central policy owns the decision; routing middleware delegates to it. Nothing else re-derives the rule from role predicates.

## Migration priorities

When choosing what to migrate next, prioritise:

1. **User-facing features with active development** — avoids building new legacy code.
2. **Domains with complex forms** — typed + validated client-side schemas are a significant improvement over legacy forms.
3. **Domains with high change frequency** — reduces ongoing maintenance cost in legacy code.

Admin-only features that work and change infrequently are lower priority.

## Icon libraries / UI primitives

Don't mix UI primitive libraries (e.g., Font Awesome in legacy, Lucide in growth) within a single rendering context. Pick one per path and stick to it.
