# Port Naming

Ports follow **Cockburn's for-some-use-case convention** from the original 2005 hexagonal-architecture paper. A port is named for what the application *uses* it for, not for what the technology behind it provides.

## IRON LAW

**EVERY PORT INTERFACE NAME STARTS WITH `For`.**

Files in `app/Application/<Context>/Ports/` are named `For<UseCase>` and their interface matches. No exceptions for "this one's awkward in the new style" — pick the awkward but consistent name; the codebase reads as one voice.

## Patterns

**Canonical form: `For<Gerund><PluralDirectObject>`.** Verb expresses the use case; direct object names what the verb operates on. Avoid prepositions ("about", "for", "to") — pick a verb whose direct object names the thing.

| Category | Pattern | Example |
|---|---|---|
| Repository — **read** | `ForFinding<Plural>` | `ForFindingClaims`, `ForFindingLeaves` |
| Repository — **write** | `ForStoring<Plural>` | `ForStoringClaims`, `ForStoringLeaves` |
| Read-only reference data | `ForLookingUp<Plural>` | `ForLookingUpCountries`, `ForLookingUpTemplates` |
| Notifications about a subject | `ForSending<Subject>Notifications` | `ForSendingClaimNotifications` |
| External CRM | `ForSyncing<Subject>WithCrm` | `ForSyncingClaimsWithCrm` (vendor-neutral — not `WithZoho`) |
| External HRIS — read | `ForFetching<Subject>FromHris` | `ForFetchingEmployeesFromHris` |
| Storage | `ForStoring<Plural>` | `ForStoringDocuments` |
| Email | `ForSendingEmails` | — |
| Event bus | `ForPublishingEvents` | — |
| Job dispatcher | `ForDispatchingJobs` | — |
| Command bus | `ForDispatchingCommands` | — |
| Logging | `ForLoggingMessages` | — |
| Analytics events | `ForLoggingAnalyticsEvents` | — |
| Feature flags | `ForReadingFeatureFlags` | — |
| Calculator | `ForCalculating<Subject>` | `ForCalculatingPayroll` |
| Importer | `ForImporting<Subject>` | `ForImportingPayroll` |
| Two-factor | `ForVerifyingTwoFactorCodes` | — |
| Document scanning | `ForScanningDocuments` | — |
| Broadcast channel | `ForBroadcastingNotifications` | — |

## Repositories split into two ports

Repositories are **split** by read/write per Cockburn-purist style. A single concrete adapter can implement both:

```
// Application/Claim/Ports/ForFindingClaims
interface ForFindingClaims {
    find(id: int): ?Claim
}

// Application/Claim/Ports/ForStoringClaims
interface ForStoringClaims {
    create(attributes: dict): Claim
    update(id: int, attributes: dict): Claim
}

// Infrastructure/Persistence/Eloquent/Claim/EloquentClaims
class EloquentClaims implements ForFindingClaims, ForStoringClaims { ... }

// tests/Support/InMemory/Claim/InMemoryClaims
class InMemoryClaims implements ForFindingClaims, ForStoringClaims { ... }
```

Consumers only depend on the port they need.

## Method names

Method names describe **caller intent**, not technology shape:

- `find(id)` — caller asks: "give me the entity with this id"
- `findByUserId(userId)` — caller asks: "give me the entity for this user"
- `createFromClaim(claim)` — caller asks: "push this claim to the integration"
- `notifyClaimCreated(user, claim, isImpersonating)` — caller asks: "tell people a claim was created"

Methods do **not** leak vendor vocabulary into the port surface. If `notifyClaimCreated` happens to send Slack today, the port doesn't care — that's an adapter concern.

## Adapter naming

Adapter class names stay **technology-prefixed** — they describe *what tech provides X*. Not subject to the `For<UseCase>` rule.

| Adapter kind | Pattern | Example |
|---|---|---|
| Production ORM | `Eloquent<Subject>` | `EloquentClaims` |
| Production raw DB | `Db<Subject>` | `DbSessions` |
| In-memory fake (tests) | `InMemory<Subject>` | `InMemoryClaims` |
| Recording fake (tests) | `Recording<Subject>` | `RecordingClaimNotifications` |
| Other production | `<Tech><Subject>` | `FilesystemDocumentStorage`, `HttpCrmClient` |

A single adapter can implement multiple ports — that's expected when reads and writes share state.

## When you add a new port

1. Pick the use case from the **caller's** perspective. Ask: *what does the application want done?* — not *what does the integration provide?*
2. Name the interface `For<Verb>ing<Subject>` per the table above. If no pattern fits, propose one and add it here.
3. Drop the file in `app/Application/<Context>/Ports/For<UseCase>`.
4. Production adapter goes in `app/Infrastructure/<Tech>/<Context>/` with a tech-prefixed class name.
5. In-memory or recording fake goes in `tests/Support/InMemory/<Context>/`.
6. Bind the port → adapter in the composition root.

## When NOT to apply this

- **Adapter class names** — stay tech-prefixed.
- **Domain entities, DTOs, value objects** — not ports. Stay with descriptive nouns (`Claim`, `LeaveSummary`).
