# Prohibited Patterns

## Prohibited debugging and raw-query output

These constructs must never appear in committed code:

| Pattern | Why | Alternative |
|---|---|---|
| Inline debug dumpers (`dd()`, `dump()`, `var_dump()`, `print_r()`, `console.log` as debug) | Debugging output left in production | Use the project logger (`Log::debug(...)`) or remove before commit |
| Raw query statements with string interpolation (`DB::statement(...)`, `db.execute(f"...")`) | Bypasses safe-query patterns; SQL-injection risk | Use the ORM/query builder, or raw with parameter bindings |
| Third-party REPL dumpers (`ray()`, `dbg!()` left in) | Same as above | Remove before commit |

If raw SQL is genuinely unavoidable (e.g., a complex aggregate), always use parameter bindings and document why the ORM/query builder couldn't handle it.

## Collection idioms over imperative loops

Prefer the project's collection/iterator abstraction over imperative array manipulation. The principle is language-agnostic — every modern language has functional iterator helpers.

**Prefer** (using a generic collection facade):

```
// Filter + transform
items = collect(data).filter(x => x.isActive()).map(x => x.name).all()

// Merge arrays
result = collect(base).merge(extra).all()

// Find first match
provider = collect(providers).first(p => p.supports(user))

// Membership checks
if collect(allowedIds).contains(id): ...
```

**Avoid** the corresponding imperative versions — use the collection helper equivalents.

**Exceptions — keep as-is:**

- Early returns and guard clauses (`if (!x) return`) — these are control flow, not data transformation.
- Loops with complex side effects where a chained `.each()` adds no clarity.
- Loops with `break` (take-until-inclusive) — the loop is more readable than the collection workaround.

**When returning from a method:** always materialise to a plain collection type (`.all()`, `.toArray()`, `list(...)`) to preserve the method's contract. Only return the lazy/wrapper type if the caller expects it.

## Reaching through chains

Never write `user.role.name === 'Admin'`. Use a predicate on the owning object (`user.isAdmin()`). If the predicate doesn't exist, add it. The object owns its state; callers ask it questions through its interface.

See `design-principles.md` → Tell, Don't Ask.

## Commented-out code

Delete it. Version control remembers. Commented-out code rots without anyone noticing — and the rot teaches future readers that this kind of mess is acceptable.

## Half-finished implementations

Don't ship a feature with a `// TODO: finish later` and no follow-up ticket. Either complete it, file the follow-up, or remove the entry point.

## Backwards-compatibility shims for code you control

Don't rename a variable to `_var` because you're not sure it's safe to delete. If it's unused, delete it. Don't re-export a removed type to keep an old import path working — fix the import. Don't add `// removed for X` placeholder comments. If you are certain something is unused, delete it completely.
