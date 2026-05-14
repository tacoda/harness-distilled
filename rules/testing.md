# Testing

Tests are the primary quality gate and the safety net for the entire codebase. Every change must pass the full test suite before commit. Tests verify **behaviour, not implementation**.

## Test pyramid

Many fast unit tests at the application/use-case tier; fewer integration tests at adapter boundaries; very few end-to-end tests through the full stack. Don't invert the pyramid.

## Testing Philosophy — Classical / Chicago school

**State-based verification is the default.** Feed input, check output and observable state on the fake.

### IRON LAW

**MOCKS ARE ONLY ACCEPTABLE IN ADAPTER INTEGRATION TESTS.**

The production adapter that wraps a framework facade (`Mail`, `Queue`, `Event`, `Storage`, an HTTP client, etc.) is itself code under test — and verifying it requires asserting that it delegates correctly to the framework. That's the one place a mock (or a framework `::fake()` helper) earns its keep: the test target *is* the adapter; the framework fake *is* the boundary.

Everywhere else, fakes and spies behind ports replace every use of mocking libraries (Mockery, `unittest.mock`, Jest mocks of internal collaborators, etc).

A mock outside an adapter integration test is a defect. A mock in a new test outside that scope is a regression; one in an existing test is debt to be removed on contact. There is no "transitional" carve-out — if a collaborator has no port yet, the port-ification *is* the work.

If you find yourself reaching for a mocking library while writing anything that isn't an adapter integration test, stop and either:
- (a) Write an in-memory fake against an existing port, or
- (b) Add the port and a recording fake, or
- (c) Stop, surface the gap, and port-ify the collaborator first.

### "Built-in" framework fakes are mocks

Helpers like `Mail::fake()`, `Queue::fake()`, `Event::fake()`, `Storage::fake()` swap the real implementation with a recording double in global facade state, verified via `::assertSent()` / `::assertPushed()` / `::assertDispatched()`. **That's behaviour verification against a test double in global state — a mock by every meaningful definition.** They fall under the iron law: they belong **only in adapter integration tests** for the adapter that wraps them.

Outside adapter integration tests, replace each with the corresponding port + recording adapter on contact:

| Framework fake | Replace with |
|---|---|
| `Mail::fake()` | `ForSendingEmails` + `RecordingMailer` |
| `Queue::fake()` | `ForDispatchingJobs` + `RecordingJobDispatcher` |
| `Event::fake()` | `ForPublishingEvents` + `RecordingEventBus` |
| `Notification::fake()` | `ForSendingNotifications` + `RecordingNotifications` |
| `Storage::fake()` | `ForStoringFiles` + `InMemoryFiles` |

In adapter integration tests for the production adapter, framework fakes are not just allowed — they're the correct tool. There, the adapter is what's under test, and the framework fake is the boundary the adapter must delegate across.

### Choosing a test double

| Code under test | Doubles |
|---|---|
| **Port boundary (use-case tier)** — Action wired to a port interface | Fakes / spies only. In-memory fakes for repositories, recording fakes for outbound side-effects. State verification. |
| **Domain (pure)** — value object / entity / pure service | Real objects. Reach for a fake only when a real collaborator is impractical (clock, randomness, filesystem, external SDK) — and only via its port. |
| **Adapter integration tests** — the production adapter that wraps a framework facade | Framework `::fake()` helpers belong here. |
| **API/HTTP integration tier** — full HTTP stack | Real persistence adapters + `RefreshDatabase`. Recording fakes at external-service ports. |

### Pre-existing mocks during migration

While porting an existing codebase to this rule, mocks already in non-adapter tests are removed on contact — when you touch a test file, port-ify what it mocks. Don't leave them behind a `MOCK-DEBT` marker hoping someone else will pick it up; if the test is in your diff, the cleanup is in your diff too.

If the cleanup is genuinely larger than the current PR, **don't touch the test in this PR.** Leave it untouched until a dedicated port-ification card moves the collaborator. Mixing scope is worse than deferring it.

### Behaviour verification is the last resort

Only when there is no observable state — e.g., confirming an outbound webhook fired. Prefer recording fakes (which capture *what* was sent) over `shouldReceive()->once()` (which captures only *that* it was sent).

```
// GOOD — state verification, real Action, in-memory fakes behind ports
users = new InMemoryUsers()
mailer = new RecordingMailer()
container.swap(ForFindingUsers, users)
container.swap(ForStoringUsers, users)
container.swap(ForSendingEmails, mailer)

action = container.get(EnableTwoFactorAction)
result = action.execute(user)

assert users.find(user.id).hasTwoFactorEnabled()
assert len(mailer.sent) == 1
```

## Test tiers

| Tier | Scope | External infra | When to add |
|---|---|---|---|
| **Use-case** | Action wired to port interfaces | In-memory adapters; no DB | Default for new application code — fastest tier |
| **Adapter integration** | Production adapter against real infra | Real DB / real framework | When testing the adapter itself |
| **API / HTTP** | Full HTTP stack | Real persistence; recording fakes at external ports | New API surface |
| **Frontend integration** | Component / page with mocked API | API client mocked at module boundary | New UI behaviour |
| **End-to-end** | Full user flow through deployed stack | Real everything | Happy paths per role |

## Test naming

Use descriptive names that read as specifications:

- `admin_can_approve_a_pending_claim`
- `user_cannot_approve_their_own_claim`
- `approving_a_claim_sends_notification_to_employee`

Pattern: `{actor}_{can|cannot}_{action}_{condition}` or `{action}_{produces}_{outcome}`.

## Arrange-Act-Assert

Structure every test with clear separation:

```
// Arrange
user = UserFactory.withPermissions('claims.manage').create()
authenticate(user)
payload = { leave_start_date: '2026-04-01', type: 'maternity' }

// Act
response = postJson('/api/claims', payload)

// Assert
assert response.status == 201
assert database.has('claims', { user_id: user.id })
```

## Coverage priorities

1. Authentication (401 for unauthenticated)
2. Authorization (403 for unauthorized)
3. Validation (422 for invalid input)
4. Happy path (200/201 for valid operations)
5. Edge cases and business rules
6. Event/notification firing

## Boundary testing

Test at the edges, not just the happy path:
- Empty collections, null values, zero amounts
- Maximum string lengths, date boundaries
- Permission boundaries (can vs cannot)
- State transitions (valid vs invalid next states)

## What NOT to do

- **Do not introduce new mocks.** Use a port + in-memory fake or recording fake.
- **Do not mock the database** — use the API tier with real persistence, OR the use-case tier with in-memory adapters.
- **Do not use behaviour verification when state verification is possible.**
- **Do not assert on exact error message strings** — assert on status codes and structure.
- **Do not use `sleep()` in tests** — use `waitFor` / `assertEventually`.
- **Do not test implementation details** (private methods, internal state) — test behaviour.
- **Do not mock child components in frontend tests** — render the real component tree; mock only the API-client module.
