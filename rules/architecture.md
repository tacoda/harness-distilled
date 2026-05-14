# Architecture — Ports & Adapters

All use cases follow **hexagonal architecture** (ports and adapters). Application code talks to **port interfaces**. Production wiring binds those ports to **real adapters**. Tests bind them to **in-memory adapters** — so the fastest test tier runs in milliseconds without real infrastructure.

## Why

- A fast test tier that skips real infrastructure entirely.
- Swappable adapters (a different CRM, a different storage, a different mailer) without rewriting business logic.
- Clear seams: the boundary between *what the system does* (Application) and *how it's persisted/integrated* (Infrastructure) is enforced by namespace.

## Directory Layout

```
app/
  Application/<Context>/Ports/             ← For<UseCase> port interfaces
    ForFindingUsers.<ext>
    ForStoringUsers.<ext>
    ForSendingLeaveNotifications.<ext>
  Application/<Context>/Actions/           ← use cases that orchestrate via ports
    GetEmployeeDashboardAction.<ext>
  Application/<Context>/Dto/               ← immutable data crossing the port boundary
    LeaveSummary.<ext>
  Infrastructure/<Tech>/<Context>/         ← production adapters
    EloquentUserRepository.<ext>
    HttpCrmClient.<ext>

tests/
  Support/InMemory/<Context>/              ← in-memory adapters for tests
    InMemoryUserRepository.<ext>
  Unit/Application/<Context>/              ← use-case tests against in-memory adapters
    GetEmployeeDashboardActionTest.<ext>
  Unit/Infrastructure/<Tech>/<Context>/    ← adapter integration tests (real infra)
    EloquentUserRepositoryTest.<ext>
```

## What crosses the port boundary

**DTOs only.** Ports return immutable data, never framework models (Eloquent / ActiveRecord / etc). The production adapter maps `Model` → DTO; the in-memory adapter constructs DTOs directly. Application code never sees the framework's model layer.

If a port returns a framework model, every test needs real infrastructure to stand up the model — defeating the point of the port.

## Repositories split read and write

A consumer that only reads should ask only for the read port. A consumer that writes asks for the write port. A consumer that does both asks for both.

```
// app/Application/Claim/Ports/ForFindingClaims
interface ForFindingClaims {
    find(id: int): ?Claim
    findByUserId(userId: int): Claim[]
}

// app/Application/Claim/Ports/ForStoringClaims
interface ForStoringClaims {
    create(attributes: dict): Claim
    update(id: int, attributes: dict): Claim
}
```

A single production adapter can implement both — Eloquent / ActiveRecord / etc adapters typically do. In tests, one in-memory class implements both for shared state.

## Bindings live in one place

All port→adapter bindings live in a single composition root (e.g. a service provider, a `Container` setup module, a DI configuration file). Application code never constructs adapters directly — it type-hints the port and resolves through the container.

For split repositories, register the concrete as a singleton and bind both ports to it so they share the same instance.

## When to add a port

Add a port when:
- You're writing an Action that needs persistence or external integration.
- You want the Action's tests in the fast tier (no real infrastructure).

Don't add a port for:
- Pure domain helpers that don't escape application code.
- Speculation — add the port the first time an Action needs it, not before.

## See also

- `port-naming.md` — the `For<UseCase>` naming catalog.
- `testing.md` — the use-case tier and in-memory adapters.
