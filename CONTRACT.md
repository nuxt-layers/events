# Events public contract

| Item | Definition |
|---|---|
| Artefact | Events — Domain capability, service subtype; stateful framework-independent TypeScript core with optional Nuxt HTTP and presentation contribution |
| Package | `@nuxt-layers/events` |
| Contract | **1.0.0-target** (compatibility identifier `1`) |
| Status | Target contract only. No implementation, package release, runtime export or verification exists. It is not an accepted operational dependency. |

Events keeps the authoritative definition, publication, programme and schedule of organised activities, from one meeting to a multi-day, recurring or online programme. Organisers plan and manage them; visitors discover what they may see; other artefacts consume versioned event facts.

**Events owns** events, occurrences, series and recurrence exceptions, programme items and sessions, time and place intent, visibility and audience, event-specific restrictions, lifecycle and publication, change history, associations to other records, the status of its own coordination requests, provider mappings, imports and exports.

**Events does not own** people, accounts, groups or access decisions (IAM artefacts); invitations, responses, participants or presence (Attendance); guest credentials (Authentication); reservable places, holds, waitlists or booking commitments (Booking); venue suitability, safety or occupancy (Facility, Asset or the qualified authority); place facts (Location); policy or procedures (Policy, Workflow); price, checkout, orders, payments or entitlements (their owners); transport, timers, delivery or connector credentials (Message Queue, Scheduler, Notifications, Integrations); files, content safety, search, analytics, evidence custody or diagnostics (their owners).

An event's ceiling is not a seat inventory, admission, entitlement or safety certificate. A peer's success is never an Events success, and an Events change never implies a booking release or refund. Terms: **must**, **refuses** and **returns** are mandatory. *Selected* means the host enabled the mode that needs a provider; a selected provider is mandatory for that mode.

**Contents:** [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Client and server functions](#client-and-server-functions) · [Operations](#operations) · [Lifecycle and rules](#lifecycle-and-rules) · [Errors](#errors) · [HTTP](#http) · [Events](#events) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [You will hit this](#you-will-hit-this) · [Relationships](#inter-artefact-relationships) · [Reconciliation](#provider-and-consumer-reconciliation) · [Lifecycle](#composition-lifecycle-and-recovery) · [Versioning](#compatibility-versioning-and-deprecation) · [Substitutes](#contract-conformant-substitutes) · [Consumer obligations](#consumer-obligations) · [Acceptance](#acceptance-and-verification)

## Install

After implementation acceptance, declare `"@nuxt-layers/events": "github:nuxt-layers/events#master"` and record the resolved commit in the host lockfile. Target output is compiled ESM with TypeScript declarations, without install scripts.

| Export | Holds | Runs in |
|---|---|---|
| `@nuxt-layers/events` | `composeEvents`, `EventsRuntime`, `EventsService`, `BookingEventsFacet`, every type below | Server |
| `@nuxt-layers/events/contracts` | Types, JSON Schemas, permission, setting, error, event, audit and message-key declarations | Server and browser; no Node, Nuxt or Vue imports |
| `@nuxt-layers/events/adapters` | Adapters between published provider or consumer contracts and Events | Server |
| `@nuxt-layers/events/migrations` | `migrateEvents` | Server, migration credential |
| `@nuxt-layers/events/testing` | `createEventsSubstitute` and the conformance suite | Test only |
| `@nuxt-layers/events/nuxt` | Optional Nuxt layer: HTTP routes, pages, components, `useEvents` | Nuxt |
| `@nuxt-layers/events/presentation` | Optional Vue components and their prop and event types | Browser |
| `@nuxt-layers/events/capability` | `capability.json` | Any |

No other path is public. Never import private files or read the `events` database schema. Nuxt, Vue, UI and Theme Manager are optional peers used only by presentation.

### Compose once

```ts
import { composeEvents, type EventsBindings } from '@nuxt-layers/events'

export async function startEvents(bindings: EventsBindings) {
  const events = await composeEvents(bindings, { http: false, presentation: false })
  const ready = await events.initialise()
  if (ready.state === 'unavailable') throw new Error(ready.reasons.join(','))
  return events
}
```

```ts
function composeEvents(bindings: EventsBindings, options?: EventsOptions): Promise<EventsRuntime>

interface EventsOptions {
  http?: boolean              // default false
  presentation?: boolean      // default false; requires http, and UI and Theme Manager composed in the host
  scheduledTasks?: boolean    // default false; true states that the host's scheduler runs `tasks`
  schema?: string             // default 'events'
}
interface EventsRuntime {
  service: EventsService                                   // also satisfies BookingEventsFacet
  contextFor(caller: Caller, input?: ContextInput): Promise<Context>
  initialise(): Promise<Readiness>                         // checks migrations, role, providers, settings and time; recovers leases
  tasks: readonly { name: string; every: string; run(): Promise<void> }[]   // `every` is five-field cron, UTC
  relay(options?: { limit?: number }): Promise<{ delivered: number; failed: number }>   // drains events, coordination and audit evidence
  contributions: EventsContributions
  shutdown(deadlineMs?: number): Promise<void>             // stops admission, finishes bounded commits, releases leases; default 10000
}
interface ContextInput { ownerGroupId?: ID; purpose?: string; correlationId?: ID; deadline?: Instant }
interface Readiness { state: 'ready'|'degraded'|'unavailable'; reasons: string[]; features: Record<string, 'ready'|'disabled'|'unavailable'> }
```

Call `composeEvents` once per installation. It rejects with `EventsCompositionError { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }` when a required binding is absent or malformed. There is no fallback store or provider.

With Nuxt, add `extends: ['@nuxt-layers/events/nuxt']`, compose with `{ http: true }`, then call `provideEventsRuntime(runtime)` once. The import, composition, bindings and registration together must stay within 50 lines of capability-specific host code.

Before start-up an operator runs `migrateEvents({ pool: migrationPool, schema: 'events', runtimeRole })`. It applies owner migrations, grants and row-level security transactionally and is safe to repeat. The runtime pool must not use the migration role.

## Settings

Declared to Configuration with owner `events` and definition version 1, visibility `server` and sensitivity `organisational`; export `eventsSettingDeclarations`. Configuration owns storage, resolution and change history; Events owns validation and meaning. *Installation* is Configuration's platform scope. Event and occurrence values are domain records, never configuration.

Precedence: installation sets floors, ceilings and defaults; the tenant, then the owning group, override within them. The stricter safety or legal constraint wins; an unresolved conflict refuses the affected change. A missing required value or an unreadable revision refuses the affected command; historical reads continue. Changes apply to later commands and never rewrite committed records. No setting holds a secret.

| Key | Type and default | Bounds; level | Effect |
|---|---|---|---|
| `events.enabled` | boolean, `false` | tenant, group | Allows new creation and publication; disabling keeps servicing and recovery of existing records |
| `events.presentation-enabled` | boolean, `false` | tenant, group | Allows screens |
| `events.default-visibility` | `'restricted'\|'group'\|'public'`, `restricted` | tenant, group | New drafts only; publication is still explicit |
| `events.default-locale` | BCP 47, `en-GB` | tenant, group | New drafts only |
| `events.default-zone` | IANA zone, none | tenant, group; **required to schedule** unless the request names a zone | New drafts only |
| `events.recurrence-enabled` | boolean, `true` | tenant, group | Allows new series |
| `events.max-occurrences` | integer, 500 | 1–500 | Occurrences in one series |
| `events.horizon-days` | integer, 730 | 1–730 | Furthest series date from its start |
| `events.max-events` | integer, 100000 | ≥ 1, within installation ceiling | Events per tenant |
| `events.max-total-occurrences` | integer, 1000000 | ≥ 1, within installation ceiling | Occurrences per tenant |
| `events.max-sessions` | integer, 200 | 1–200 | Sessions per occurrence |
| `events.max-programme-items` | integer, 500 | 1–500 | Items per event |
| `events.bulk-limit` | integer, 100 | 1–100 | Items per bulk request |
| `events.page-limit` | integer, 100 | 1–200 | Default and maximum page size |
| `events.export-limit` | integer, 10000 | 1–10000 | Rows per export job |
| `events.import-bytes` | integer, 5242880 | ≤ 5 MiB | Staged import size |
| `events.job-limit` | integer, 10 | 1–10 | Concurrent jobs per tenant |
| `events.command-rate` | integer, 20 | 1–20 per second per tenant | Command admission |
| `events.cache-seconds` | integer, 60 | 0–60 | Display cache life |
| `events.scheduled-publication` | boolean, `false` | tenant, group | Needs `scheduledTasks` |
| `events.automatic-conclusion` | boolean, `false` | tenant, group | Needs `scheduledTasks` |
| `events.reminders-enabled` | boolean, `false` | tenant, group | Needs `scheduledTasks` and `notices` |
| `events.reminder-lead-minutes` | integer, 1440 | 0–10080 | Reminder time before an occurrence starts |
| `events.external-sync-enabled` | boolean, `false` | tenant, group | Needs `connectors` |
| `events.rich-content-enabled` | boolean, `false` | tenant, group | Needs `content` |
| `events.attachments-enabled` | boolean, `false` | tenant, group | Needs `media` |
| `events.required-conditions` | list of versioned policy, fact or procedure references, empty; at most 20 | tenant, group | Rechecked on the next applicable change |
| `events.retention-days` | `{ abandonedDraft: 90, jobOutput: 7, terminalSchedule: 365, receipt: 30 }` | tenant; `receipt` ≥ 30 | Review and disposal periods, subject to holds |

## Host passes

`EventsBindings` is one object. Events owns these port shapes: they state what Events consumes, not what another artefact exports. `@nuxt-layers/events/adapters` maps published providers as set out under [Provider and consumer reconciliation](#provider-and-consumer-reconciliation), so the host writes no domain adapter, store or relay.

| Binding | Required | Provider | Without it |
|---|---|---|---|
| `installationId` | Yes | Host | Composition refused |
| `database` | Yes | Application PostgreSQL 18 | Every operation refuses `events.storage-unavailable` |
| `resolveCaller` | For HTTP and screens | IAM Integration | HTTP refuses |
| `decide` | Yes | IAM Integration | Refuses `events.forbidden` or `events.dependency-unavailable` |
| `clock` | Yes | Clock, with Infrastructure's time evidence | Time-dependent commands refuse `events.time-untrusted` |
| `uuid` | Yes | UUID Generator | New records refuse |
| `configuration` | Yes | Configuration | Commands refuse `events.configuration-unavailable` |
| `audit` | Yes | Audit | Operations needing prior evidence refuse `events.audit-unavailable` |
| `diagnostics` | Yes | Logging | Bounded local fallback; readiness degraded; outcomes unaffected |
| `events` | Yes | Message Queue | Events stay in the outbox |
| `venue` | For venue-backed events | Facility, Asset, qualified authority; Location for place facts | Affected firm scheduling or publication refuses `events.venue-unverified` |
| `policy` | For governed changes | Policy | Governed changes refuse |
| `workflow` | When Policy requires a procedure | Workflow | Those changes refuse `events.procedure-required` |
| `partners` | No | Booking, Attendance and other affected owners | No coordination item is created for an unbound owner |
| `notices` | For reminders and configured notices | Notifications | Reminders disabled; a mandatory notice flow is unavailable |
| `connectors` | External mode | Integrations | External mode cannot activate; native mode remains |
| `constraints` | When rules apply | Privacy, Legal Compliance | Affected processing or disposal refuses |
| `content` | Rich content | Content Security | Rich content disabled; unsafe input refused |
| `media` | Attachments | File Library | Attachments unavailable |
| `cache` | No | Caching | Reads go to the database |

Events also depends directly on the framework-independent `@nuxt-layers/error-normalisation` and UUID contract types.

```ts
type ID = string
type Instant = string                        // canonical UTC, for example 2026-12-24T09:30:00.000Z
type LocalDate = string                      // YYYY-MM-DD
type LocalDateTime = string                  // YYYY-MM-DDTHH:mm[:ss], no offset
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Interval = { start: Instant; end: Instant }          // half-open, end after start

interface CallContext { correlationId: ID; deadline: Instant; signal?: AbortSignal }
type PortResult<T> = { state: 'ok'; value: T } | { state: 'denied'|'unavailable'|'unknown'; reference?: string }
type Call<T> = Promise<PortResult<T>>

interface Caller {                           // the fields of IAM Integration's caller that Events uses
  installationId: ID; tenantId: ID; subjectId: ID | null
  kind: 'anonymous'|'person'|'guest'|'service'
  actingGroupId?: ID; delegation?: Ref; service?: Ref; purpose: string
  assurance: { level: string; phishingResistant: boolean; authenticatedAt?: Instant; phishingResistantAt?: Instant; expiresAt?: Instant }
  correlationId?: ID
}
interface AccessResource { tenantId: ID; ownerGroupId: ID; type: string; id: ID; purpose: string }
interface AccessDecision { allowed: boolean; reason?: string; decisionRef?: string; validUntil?: Instant }

interface EventsBindings {
  installationId: ID
  database: { pool: PgPool; runtimeRole: string }                       // `pg`-compatible pool
  resolveCaller?: (event: unknown) => Promise<Caller | null>
  decide: (caller: Caller, action: EventsPermission, resource: AccessResource) => Promise<AccessDecision>
  clock: Pick<ClockInstance, 'now'|'toZone'|'toInstant'|'resolveLocal'|'add'|'isValidTimeZone'> & {   // Clock's published type
    assurance(c: CallContext): Call<{ instant: Instant; quality: 'qualified'|'degraded'|'unknown'; validUntil: Instant }>
    zoneRules(): string                                                 // identifier of the time-zone rule set in use
  }
  uuid: { generateUuid(version?: 4 | 7): UuidResult<UuidValue> }        // UUID Generator's published operation
  configuration: ConfigurationPort
  audit: AuditPort
  diagnostics: { submit(input: EventsDiagnostic): unknown }             // never awaited by domain work
  events: EventTransportPort
  venue?: VenuePort
  policy?: { evaluate(c: CallContext, facts: PolicyFacts): Call<PolicyDecision> }
  workflow?: ProcedurePort
  partners?: readonly CoordinationPartner[]
  notices?: { request(c: CallContext, notice: NoticeRequest): Call<{ accepted: boolean }> }
  connectors?: ConnectorPort
  constraints?: { check(c: CallContext, input: { scope: Scope; action: 'retain'|'dispose'|'disclose'|'process'; subject: Ref }): Call<{ outcome: 'allow'|'refuse'|'unknown'; rules: readonly Ref[] }> }
  content?: { verify(c: CallContext, input: { scope: Scope; subject: Ref; audience: 'private'|'restricted'|'public'; markup: string; digest: string }): Call<{ safe: boolean; verdict: Ref; validUntil: Instant }> }
  media?: { verify(c: CallContext, input: { scope: Scope; file: Ref }): Call<{ usable: boolean; validUntil: Instant }> }
  cache?: CacheHandle                                                   // Caching's published type, namespace `events.display`
}

interface ConfigurationPort {
  effective(c: CallContext, input: { scope: Scope; keys: readonly string[] }): Call<{ values: Record<string, unknown>; revision: string; validUntil: Instant }>
  change(c: CallContext, input: { caller: Caller; scope: Scope; set: Record<string, unknown>; expectedRevision: string; operationKey: string }): Call<{ state: 'applied'|'pending'|'rejected'; revision?: string }>
}
interface AuditPort {
  submit(c: CallContext, fact: EventsAuditFact): Call<{ status: 'accepted'|'pending'|'rejected'|'uncertain'|'unavailable'; sourceEventId: ID; evidenceId?: string; fingerprint?: string }>
  reconcile(c: CallContext, fact: EventsAuditFact, fingerprint?: string): Call<{ status: 'accepted'|'pending'|'rejected'|'uncertain'|'unavailable'; evidenceId?: string }>
}
interface EventTransportPort {
  handoff(c: CallContext, event: EventEnvelope): Call<{ outcome: 'accepted'|'duplicate'|'refused'|'unknown'; custodyId?: string }>
  reconcile(c: CallContext, eventId: ID): Call<{ outcome: 'accepted'|'duplicate'|'refused'|'unknown'; custodyId?: string }>
}
interface VenuePort {
  qualify(c: CallContext, input: { scope: Scope; place: Ref; interval: Interval; use: string; ceiling?: number }):
    Call<{ result: 'eligible'|'blocked'|'unknown'; capacityLimit?: number; evidence: Ref; observedAt: Instant; expiresAt: Instant }>
}
interface PolicyFacts {
  scope: Scope; operation: EventsOperation; operationRef: Ref; operationKey: string; digest: string
  lifecycle: EventLifecycle; visibility: Visibility; ceiling?: number; reasonCategory?: ReasonCategory
  effectiveAt: Instant; sourceRevisions: readonly Ref[]
}
interface PolicyDecision {
  outcome: 'allow'|'refuse'|'not-applicable'|'unknown'; rules: readonly Ref[]
  procedures: readonly { requirement: Ref; independentApprover: boolean }[]; validUntil: Instant
}
interface ProcedureBinding {
  operationRef: Ref; operationKey: string; revision: string
  digest: string                 // SHA-256 of the canonical consequential input, lower-case hexadecimal
  requirement: Ref; rules: readonly Ref[]; participants: readonly Ref[]
}
interface ProcedurePort {
  request(c: CallContext, input: { binding: ProcedureBinding; evaluatedAt: Instant; validUntil: Instant }): Call<{ case: Ref }>
  outcome(c: CallContext, input: { case: Ref; binding: ProcedureBinding }): Call<{ state: 'pending'|'refused'|'completed'|'unknown'; evidence?: Ref; validUntil?: Instant }>
}
type RequestedAction = 'reassess-commitments'|'reassess-roster'|'replace-due-work'|'notify'|'synchronise'
interface CoordinationPartner {
  partner: string                                  // stable owner name, for example 'booking'
  action: RequestedAction
  types: readonly EventType[]                      // changes this partner is affected by
  request(c: CallContext, input: CoordinationRequest): Call<PartnerAcknowledgement>
  readBack(c: CallContext, input: { operationId: ID }): Call<PartnerAcknowledgement>
}
interface CoordinationRequest {
  operationId: ID; partner: string; action: RequestedAction; type: EventType
  source: Ref; previousRevision?: string; original?: Interval; next?: Interval
  effectiveAt: Instant; reasonCategory?: ReasonCategory
}
interface PartnerAcknowledgement {
  operationId: ID; sourceRevision: string; status: 'not-needed'|'pending'|'committed'|'rejected'|'unknown'
  peerOperationId?: ID; reason?: string; cursor?: string; observedAt: Instant
}
interface NoticeRequest { eventId: ID; type: EventType | 'events.reminder'; scope: Scope; subject: Ref; audience: readonly Ref[]; expiresAt: Instant }
interface ConnectorPort {
  capabilities(c: CallContext, connection: Ref): Call<{ operations: readonly string[]; idempotent: boolean; readBack: boolean }>
  verify(c: CallContext, input: { connection: Ref; remoteId: string; remoteVersion: string; evidence: Ref }): Call<{ verified: boolean; observedAt: Instant }>
  submit(c: CallContext, input: { connection: Ref; operationKey: string; target: Ref; change: EventEnvelope }): Call<PartnerAcknowledgement>
  readBack(c: CallContext, input: { connection: Ref; operationKey: string }): Call<PartnerAcknowledgement>
}
```

`EventsAuditFact` and `EventsDiagnostic` are defined under [Accountable evidence](#accountable-evidence) and [Diagnostics](#diagnostics). `PgPool` is the `pg` pool type; `ClockInstance`, `UuidResult`, `UuidValue` and `CacheHandle` are imported as types from their owners' published contracts, as are `ConfigurationSettingDeclaration`, Policy's `Definition`, `SearchSourceProvider`, `ReportSource` and `SourceOwnerPort` in [Contributions](#contributions).

For `content.verify`, `subject` is the record and revision that holds the markup, `audience` is the widest audience it will reach, and `digest` is the SHA-256 of the UTF-8 markup in lower-case hexadecimal.

A port answer of `denied`, `unavailable` or `unknown`, an expired `validUntil`, or a value Events does not recognise is never positive. Events passes each call the caller's remaining deadline.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1, root package `@nuxt-layers/uuid-generator`. Use `generateUuid(version)` with version 7, or 4 where a value must not disclose its creation time. Accept only `ok === true` with the requested version, RFC variant 2, canonical lower-case `value.text` and matching 16-octet bytes. Otherwise refuse the allocation; never fabricate an identifier. Events enforces scope and uniqueness, retries a confirmed collision within a bounded policy, never overwrites, and keeps an allocated identifier on replay or import. A valid UUID grants nothing and proves no existence. Do not pass business context to the library.

## Client and server functions

### Common boundary

```ts
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local projection shapes, not a shared runtime dependency.

**Trusted context.** Obtain every `Context` from `contextFor(caller, input)` with a caller resolved on the server. The service keeps the association and refuses any other object, including a copy, with `events.forbidden`. `ownerGroupId` defaults to the caller's acting group, `purpose` to the caller's, and `deadline` to now plus 5 seconds, which is also the interactive maximum. An anonymous caller names the group whose public activities it wants; that selects a projection and grants nothing. Request content never supplies tenant, actor or authority.

**Visibility of records.** A caller sees a record when it is owned by the context's group and `decide` allows it; or it is published with `group` visibility and `decide` allows the caller as audience; or it is published `public`, in which case only the public projection is returned to callers without a further grant. Changes require the record's owning group to be the context's group. Events never joins across tenants: cross-tenant access exists only where IAM Integration resolves the caller into the owning tenant under a current delegation. An absent and an invisible record both refuse `events.forbidden`.

**Results.** `rejected` and query `refused` mean no effect and no verified value. `pending` means durably accepted; `unknown` means an effect may exist. For both, call `getAction` with `operation.id` or repeat the same operation key. Never issue a new key to retry. A deadline or cancellation does not prove that nothing happened. A positive result is never produced from stale, partial, contradictory or pending evidence.

**Commands.** `operationKey` is 1–128 ASCII characters and binds scope, actor, operation and canonical input. The same key and input returns the original result after a current access check; changed input rejects `events.idempotency-conflict`. `command.expectedRevision` is mandatory when the input names an existing record that the command changes or adds a child to; it refers to that record (`id`, else `occurrenceId`, else `eventId`). A stale value rejects `events.stale-revision`. A revision is the decimal text of a positive integer that only increases; treat other owners' revisions as opaque.

**Queries.** Side-effect-free except required accountable observation. `validUntil` is at most `events.cache-seconds` after `observedAt`, and no later than any contributing decision or evidence. Recheck currentness before each consequential use.

### Booking-facing facet

This facet is the compatible subset published for Booking. `EventsService` extends it.

```ts
type Occurrence = { ref: Ref; event: Ref; interval: Interval; zone: string; state: string; place?: Ref }
type Session = { ref: Ref; occurrence: Ref; interval: Interval; state: string }
type RestrictionView = { target: Ref; effective: Interval; permitted: boolean; capacityCeiling?: number; closures: readonly Interval[]; evidence: readonly Ref[] }
interface BookingEventsFacet {
  getOccurrence(c: Context, input: { id: ID }): Promise<QueryResult<Occurrence>>
  getProgramme(c: Context, input: { eventId: ID }): Promise<QueryResult<readonly Session[]>>
  getEventRestrictions(c: Context, input: { eventId?: ID; occurrenceId?: ID; effectiveAt: Instant }): Promise<QueryResult<RestrictionView>>
}
```

Needs `events:discover` with current visibility and source scope.

- `Occurrence.state` is `scheduled`, `postponed`, `cancelled` or `concluded`; only `scheduled` supports a new commitment. Treat an unrecognised value as not usable. A postponed or cancelled occurrence carries its last committed interval, which is **not** a current schedule; an occurrence that never had one refuses `events.invalid-state`. `place` is present only when the place has a typed reference.
- `Session.state` is `scheduled` or `cancelled`.
- `getEventRestrictions` takes exactly one of `eventId` and `occurrenceId`, else `events.invalid-input`. `target` is that record's reference with its revision.
- `permitted` is `true` only when, at `effectiveAt`, the event is active and published, the target is scheduled and every required condition is currently verified. `false` is a verified negative.
- `capacityCeiling` is the strictest applicable limit in persons: event, occurrence override and verified venue limit. Absent means unspecified, not unlimited. It is never available places.
- `effective` starts when the applicable restriction revision took effect and ends at the next revision's effective instant, or otherwise at the end of the target's last scheduled occurrence. A target with no such occurrence refuses `events.invalid-state`.
- `closures` are the parts of `effective` when participation is closed: before the opening instant and from the closing instant.
- Events owns programme and schedule, not seats or allocation. Booking verifies coverage of its requested interval and current access before confirming.

### Types

```ts
type EventsPermission = 'events:discover'|'events.joining:read'|'events:create'|'events:edit'|'events:schedule'|'events:publish'
  |'events:cancel'|'events:conclude'|'events:restrict'|'events:associate'|'events:history'|'events:correct'|'events:archive'
  |'events:reconcile'|'events:integrate'|'events:import'|'events:export'|'events:report'|'events:configure'|'events:operate'
  |'events.worker:run'|'events.source:intake'
type EventLifecycle = 'draft'|'active'|'cancelled'|'concluded'
type Publication = 'unpublished'|'published'|'withdrawn'
type Visibility = 'restricted'|'group'|'public'
type OccurrenceState = 'scheduled'|'postponed'|'cancelled'|'concluded'
type Fold = 'earlier'|'later'
type ReasonCategory = 'organiser-decision'|'venue'|'safety'|'weather'|'host-unavailable'|'low-demand'|'legal'|'correction'|'other'
interface Reason { category: ReasonCategory; note?: string }          // note at most 1000, restricted to organisers

type EventTime =
  | { kind: 'timed'; start: LocalDateTime; end: LocalDateTime; zone: string; startFold?: Fold; endFold?: Fold }
  | { kind: 'all-day'; startDate: LocalDate; endDate: LocalDate; zone: string }    // endDate exclusive
interface ResolvedTime { time: EventTime; interval: Interval; startOffset: string; endOffset: string; zoneRules: string; reviewRequired: boolean }

interface PlaceInput {
  mode: 'physical'|'online'|'hybrid'|'none'
  reference?: Ref                  // Location, Facility or Asset record
  addressText?: string             // at most 500; organiser-entered, not certified
  joiningUri?: string              // HTTPS, at most 2048; restricted
  accessibility?: string           // at most 2000; public
}
interface Place extends PlaceInput { verification?: { evidence: Ref; observedAt: Instant; expiresAt: Instant } }

interface LocaleVariant { locale: string; title: string; description?: string }
interface EventFields {
  title: string                    // 1–200
  description?: string             // at most 32 KiB
  descriptionFormat: 'plain'|'rich'
  language: string                 // BCP 47
  variants: readonly LocaleVariant[]      // at most 20, separately approved
  categories: readonly Ref[]       // at most 20
  hosts: readonly Ref[]            // at most 20
  media: readonly Ref[]            // at most 10
  visibility: Visibility
  audience: readonly Ref[]         // at most 50 groups of the same tenant; required for 'group'
  defaultPlace?: PlaceInput
  defaultZone?: string
}
interface EventView extends Omit<EventFields, 'defaultPlace'> {
  ref: Ref                         // owner 'events', type 'event'
  organiserGroup: Ref
  defaultPlace?: Place
  lifecycle: EventLifecycle; publication: Publication; archived: boolean
  restrictionRevision: string; publishedRevision?: string
  scheduledPublicationAt?: Instant
  authority: 'native'|'external'
  createdAt: Instant; updatedAt: Instant
  actions: readonly EventsOperation[]      // operations the caller may currently attempt
}

interface OccurrenceFields { time: EventTime; place?: PlaceInput; restriction?: RestrictionInput }
interface OccurrenceView extends Occurrence {      // ref type 'occurrence'
  state: OccurrenceState
  schedule?: ResolvedTime          // absent when postponed or cancelled without a current time
  previousInterval?: Interval
  seriesId?: ID; recurrenceKey?: string
  placeDetail?: Place
  reasonCategory?: ReasonCategory; note?: string
  activity: { revision: string; sequence: number }    // orders every fact about this occurrence
}

interface Track { label: string; exclusive: boolean }        // label at most 100
interface ProgrammeItemInput { id?: ID; title: string; description?: string; hosts: readonly Ref[]; order: number; track?: Track }
interface ProgrammeItem extends Omit<ProgrammeItemInput, 'id'> { ref: Ref; event: Ref }
interface SessionFields { programmeItemId?: ID; title: string; description?: string; hosts: readonly Ref[]; time: EventTime; place?: PlaceInput; track?: Track }
interface SessionView extends Session {
  state: 'scheduled'|'cancelled'
  programmeItemId?: ID; title: string; description?: string; hosts: readonly Ref[]; order: number; track?: Track
  schedule: ResolvedTime; placeDetail?: Place
}

interface RestrictionInput {
  ceiling?: number                 // 1–1,000,000 persons
  eligibilitySummary?: string      // at most 2000
  opensAt?: Instant; closesAt?: Instant          // opensAt before closesAt
  accessibility?: string
  policies: readonly Ref[]; facts: readonly Ref[]; procedures: readonly Ref[]     // at most 20 each
  effectiveAt: Instant
}
interface RestrictionDetail extends RestrictionView, Partial<Omit<RestrictionInput, 'effectiveAt'|'ceiling'>> { revision: string }

type Weekday = 'mo'|'tu'|'we'|'th'|'fr'|'sa'|'su'
interface RecurrencePattern {
  frequency: 'daily'|'weekly'|'monthly'|'yearly'
  interval: number                 // 1–52
  weekdays?: readonly Weekday[]    // weekly only
  monthDay?: number                // monthly only; default the anchor day
  until?: LocalDate; count?: number          // exactly one; until is inclusive
}
interface SeriesIntent {
  anchor: EventTime                // first nominal occurrence
  pattern: RecurrencePattern
  exclusions: readonly string[]    // recurrence keys
  additions: readonly EventTime[]
  exceptions: readonly { key: string; action: 'skip'|'replace'|'fold'; replacement?: EventTime; fold?: Fold }[]
  place?: PlaceInput; restriction?: RestrictionInput
}
interface SeriesView { ref: Ref; event: Ref; intent: SeriesIntent; state: 'active'|'retired'; occurrenceIds: readonly ID[] }
interface SeriesPreview {
  items: readonly { key: string; time?: EventTime; issue?: 'dst-gap'|'dst-ambiguous'|'missing-date'|'conflict'; existingOccurrenceId?: ID; effect: 'create'|'keep'|'change'|'cancel'|'skip' }[]
  complete: boolean; digest: string; expiresAt: Instant
}

interface Page<T> { items: readonly T[]; nextCursor?: string; asOfRevision: string; completeness: 'complete'|'partial' }
interface Query<F = {}> { filter?: F; cursor?: string; limit?: number; sort?: 'start'|'title'|'updated'|'status'; direction?: 'asc'|'desc' }
interface EventFilter {
  reach?: 'owned'|'visible'        // default 'owned'; 'visible' adds audience and public records
  lifecycle?: readonly EventLifecycle[]; publication?: readonly Publication[]; visibility?: readonly Visibility[]
  state?: readonly OccurrenceState[]; during?: Interval; category?: ID; place?: ID; mode?: PlaceInput['mode']
  language?: string; text?: string; seriesId?: ID; eventId?: ID; archived?: boolean
}

interface Association { ref: Ref; event: Ref; occurrenceId?: ID; source: Ref; purpose: string; disclosure: 'organiser'|'audience'|'public'; state: 'linked'|'revoked'|'invalid' }
interface HistoryEntry {
  subject: Ref; previousRevision?: string; revision: string; changed: readonly string[]
  before?: Readonly<Record<string, unknown>>; after?: Readonly<Record<string, unknown>>
  effectiveAt: Instant; recordedAt: Instant; reason?: Reason; actor?: Ref; evidence: readonly Ref[]; correlationId?: ID
}
type ProposedChange =
  | { operation: 'reviseEvent'; fields: Partial<EventFields> }
  | { operation: 'cancelEvent' }
  | { operation: 'reviseOccurrence'; occurrenceId: ID; fields: Partial<OccurrenceFields> }
  | { operation: 'postponeOccurrence'|'cancelOccurrence'; occurrenceId: ID }
  | { operation: 'defineEventRestrictions'; occurrenceId?: ID; restriction: RestrictionInput }
interface ImpactPreview {
  eventRevision: string
  occurrences: readonly { id: ID; before?: Interval; after?: Interval }[]
  partners: readonly { partner: string; action: RequestedAction; status: 'known'|'unknown'; observedAt?: Instant }[]
  digest: string; expiresAt: Instant               // at most 15 minutes
}
interface CoordinationItem {
  ref: Ref; operationId: ID; partner: string; action: RequestedAction; source: Ref
  status: PartnerAcknowledgement['status']; attempts: number; dueAt?: Instant; cursor?: string
  peerOperationId?: ID; safeReason?: string; interventionRequired: boolean
  resolution?: { kind: 'peer-evidence'|'closed'; reason: string; evidence?: Ref; actor: Ref; at: Instant }
}
interface Action {
  ref: Ref; operation: EventsOperation
  state: 'accepted'|'pending'|'running'|'committed'|'partial'|'rejected'|'cancelled'|'unknown'
  code?: string; receipts: readonly Ref[]; dueAt?: Instant; expiresAt?: Instant
  items?: readonly { index: number; state: 'committed'|'rejected'|'unknown'; code?: string; ref?: Ref }[]
}
interface ProviderMapping {
  ref: Ref; event?: Ref; occurrenceId?: ID; connection: Ref; remoteId: string; authorityScope: 'definition'|'schedule'|'programme'
  authority: 'native'|'external'; remoteVersion?: string; localRevision?: string; watermark?: string
  state: 'active'|'conflict'|'paused'|'retired'
}
interface ProviderConflict { ref: Ref; mapping: Ref; local: HistoryEntry; remote: Readonly<Record<string, unknown>>; remoteVersion: string }
interface ExternalProposal { connection: Ref; remoteId: string; remoteVersion: string; baseLocalRevision?: string; change: Partial<EventFields> | OccurrenceFields; evidence: Ref }
interface ImportRow { index: number; uid: string; effect: 'create'|'revise'|'unchanged'|'conflict'|'rejected'; warnings: readonly string[]; code?: string }
interface MeasureQuery {
  during: Interval; zone: string
  groupBy?: readonly ('group'|'category'|'event'|'day'|'week'|'month'|'status')[]; filter?: EventFilter
}
interface MeasureReport {
  rows: readonly { group: Readonly<Record<string, string>>; events: number; occurrences: number; scheduledSeconds: number
    concludedSeconds: number; changes: number; cancellations: number; programmeItems: number; sessions: number
    pendingCoordination: number; oldestPendingSeconds: number; providerConflicts: number }[]
  asOfRevision: string; observedAt: Instant; completeness: 'complete'|'partial'
}
```

`reviewRequired` marks a future time affected by a later zone-rule change; Events never moves a committed occurrence silently. All strings are Unicode. Protected fields (`joiningUri`, `note`, `actor`, policy references, unpublished variants) are omitted, not blanked, for callers without the needed permission. The **public projection** is: reference, organiser group reference, title, description, language, published variants, categories, media, lifecycle, publication, place mode, public address text and accessibility, schedule, zone, state, programme titles and times, and the public restriction facts (`permitted`, ceiling, closures, eligibility summary).

## Operations

`EventsService` methods take `(c: Context, input)`. A query returns `Promise<QueryResult<T>>`; a command (marked ✔) returns `Promise<CommandResult<T>>` and its input also has `command: Command`. Paths are relative to `/api/events/v1`; `—` means typed server use only.

| Method | ✔ | HTTP | Permission | Input → value |
|---|---|---|---|---|
| `createEvent` | ✔ | `POST /events` | `events:create` | `Partial<EventFields> & { title }` → `EventView` |
| `reviseEvent` | ✔ | `PATCH /events/:id` | `events:edit` | `{ id, fields: Partial<EventFields>, reason?, previewDigest? }` → `EventView` |
| `publishEvent` | ✔ | `POST /events/:id/publish` | `events:publish` | `{ id }` → `EventView` |
| `schedulePublication` | ✔ | `POST /events/:id/publication-schedule` | `events:publish` | `{ id, at }` → `Action` |
| `cancelScheduledPublication` | ✔ | `DELETE /events/:id/publication-schedule` | `events:publish` | `{ id, reason }` → `Action` |
| `unpublishEvent` | ✔ | `POST /events/:id/withdraw` | `events:publish` | `{ id, reason }` → `EventView` |
| `cancelEvent` | ✔ | `POST /events/:id/cancel` | `events:cancel` | `{ id, reason, previewDigest }` → `EventView` |
| `concludeEvent` | ✔ | `POST /events/:id/conclude` | `events:conclude` | `{ id }` → `EventView` |
| `archiveEvent`, `restoreEvent` | ✔ | `POST /events/:id/archive`, `/restore` | `events:archive` | `{ id, reason }` → `EventView` |
| `deleteDraft` | ✔ | `DELETE /events/:id` | `events:archive` | `{ id }` → `{ disposed: Ref }` |
| `getEvent` | | `GET /events/:id` | `events:discover` | `{ id }` → `EventView` |
| `listEvents` | | `GET /events` | `events:discover` | `Query<EventFilter>` → `Page<EventView>` |
| `getProgrammeItems` | | `GET /events/:id/programme-items` | `events:discover` | `{ eventId }` → `readonly ProgrammeItem[]` |
| `getProgramme` | | `GET /events/:id/programme` | `events:discover` | `{ eventId }` → `readonly SessionView[]` |
| `reviseProgramme` | ✔ | `PUT /events/:id/programme` | `events:edit` | `{ eventId, items: ProgrammeItemInput[] }` → `readonly ProgrammeItem[]` |
| `addSession` | ✔ | `POST /occurrences/:id/sessions` | `events:schedule` | `{ occurrenceId, session: SessionFields }` → `SessionView` |
| `reviseSession` | ✔ | `PATCH /sessions/:id` | `events:schedule` | `{ id, fields: Partial<SessionFields>, reason }` → `SessionView` |
| `cancelSession` | ✔ | `POST /sessions/:id/cancel` | `events:schedule` | `{ id, reason }` → `SessionView` |
| `scheduleOccurrence` | ✔ | `POST /events/:id/occurrences` | `events:schedule` | `{ eventId, occurrence: OccurrenceFields }` → `OccurrenceView` |
| `reviseOccurrence` | ✔ | `PATCH /occurrences/:id` | `events:schedule` | `{ id, fields: Partial<OccurrenceFields>, reason, previewDigest? }` → `OccurrenceView` |
| `postponeOccurrence` | ✔ | `POST /occurrences/:id/postpone` | `events:schedule` | `{ id, reason }` → `OccurrenceView` |
| `cancelOccurrence` | ✔ | `POST /occurrences/:id/cancel` | `events:cancel` | `{ id, reason }` → `OccurrenceView` |
| `concludeOccurrence` | ✔ | `POST /occurrences/:id/conclude` | `events:conclude` | `{ id }` → `OccurrenceView` |
| `discardOccurrence` | ✔ | `DELETE /occurrences/:id` | `events:schedule` | `{ id }` → `{ disposed: Ref }` |
| `getOccurrence` | | `GET /occurrences/:id` | `events:discover` | `{ id }` → `OccurrenceView` |
| `getOccurrences` | | `GET /occurrences` | `events:discover` | `Query<EventFilter>` → `Page<OccurrenceView>` |
| `previewSeries` | | `POST /series/preview` | `events:schedule` | `{ eventId, intent: SeriesIntent, seriesId?, from?: string, scope?: 'one'\|'future'\|'all', action?: 'revise'\|'cancel' }` → `SeriesPreview` |
| `createSeries` | ✔ | `POST /events/:id/series` | `events:schedule` | `{ eventId, intent, previewDigest }` → `SeriesView` |
| `getSeries` | | `GET /series/:id` | `events:discover` | `{ id }` → `SeriesView` |
| `listSeries` | | `GET /series` | `events:discover` | `Query<EventFilter>` → `Page<SeriesView>` |
| `reviseSeries` | ✔ | `POST /series/:id/revise` | `events:schedule` | `{ id, scope: 'one'\|'future'\|'all', from?: string, intent, reason, previewDigest }` → `SeriesView` |
| `cancelSeries` | ✔ | `POST /series/:id/cancel` | `events:cancel` | `{ id, scope: 'one'\|'future'\|'all', from?: string, reason, previewDigest }` → `SeriesView` |
| `defineEventRestrictions` | ✔ | `PUT /events/:id/restrictions`, `/occurrences/:id/restrictions` | `events:restrict` | `{ eventId?, occurrenceId?, restriction: RestrictionInput, previewDigest? }` → `RestrictionDetail` |
| `getEventRestrictions` | | `GET /events/:id/restrictions`, `/occurrences/:id/restrictions` | `events:discover` | `{ eventId?, occurrenceId?, effectiveAt }` → `RestrictionDetail` |
| `assessChangeImpact` | | `POST /events/:id/impact-preview` | `events:edit` and that of the proposed operation | `{ eventId, change: ProposedChange }` → `ImpactPreview` |
| `requestPeerReconciliation` | ✔ | `POST /coordination/:id/retry` | `events:reconcile` | `{ id, reason }` → `CoordinationItem` |
| `getCoordination` | | `GET /coordination/:id` | `events:reconcile` | `{ id }` → `CoordinationItem` |
| `listCoordination` | | `GET /coordination` | `events:reconcile` | `Query<{ eventId?: ID; partner?: string; status?: CoordinationItem['status'] }>` → `Page<CoordinationItem>` |
| `resolveCoordination` | ✔ | `POST /coordination/:id/resolve` | `events:reconcile` | `{ id, resolution: 'peer-evidence'\|'closed', reason, evidence?: Ref }` → `CoordinationItem` |
| `linkDomainReference` | ✔ | `POST /events/:id/associations` | `events:associate` | `{ eventId, occurrenceId?, source, purpose, disclosure }` → `Association` |
| `unlinkDomainReference` | ✔ | `DELETE /associations/:id` | `events:associate` | `{ id, reason }` → `Association` |
| `correctHistory` | ✔ | `POST /events/:id/corrections` | `events:correct` | `{ eventId, subject: Ref, ofRevision, facts, reason, effectiveAt }` → `HistoryEntry` |
| `getEventHistory` | | `GET /events/:id/history` | `events:history` | `{ eventId, asOf?, ofRevision?, cursor?, limit? }` → `Page<HistoryEntry>` |
| `proposeExternalEventChange` | ✔ | `POST /provider/changes` | `events:integrate`, registered connector service | `ExternalProposal` → `{ disposition: 'committed'\|'pending'\|'conflict'\|'duplicate'\|'stale'; ref?: Ref }` |
| `configureProviderMapping` | ✔ | `POST /provider/mappings` | `events:integrate` | `{ id?, eventId?, connection, remoteId, authorityScope, authority, state }` → `ProviderMapping` |
| `resolveProviderConflict` | ✔ | `POST /provider/conflicts/:id/resolve` | `events:integrate` | `{ id, decision: 'keep-local'\|'accept-remote', reason }` → `ProviderMapping` |
| `getProviderSyncStatus` | | `GET /provider/status` | `events:integrate` | `Query<{ connection?: ID }>` → `Page<ProviderMapping & { conflicts: readonly ProviderConflict[] }>` |
| `previewImport` | ✔ | `POST /imports/preview` | `events:import` | `{ format: 'json'\|'ics', content, connection? }` → `{ action: Action; digest: string; rows: readonly ImportRow[] }` |
| `applyImport` | ✔ | `POST /imports` | `events:import` | `{ previewId, digest }` → `Action` |
| `exportEventSchedule` | ✔ | `POST /exports` | `events:export` | `{ filter: EventFilter, format: 'json'\|'ics'\|'csv', locale }` → `Action` |
| `getExport` | | `GET /exports/:id` | `events:export` | `{ id }` → `{ format; content: string; asOfRevision: string; completeness: 'complete'\|'partial'; expiresAt: Instant }` |
| `getAction` | | `GET /actions/:id` | permission of the original operation | `{ id }` → `Action` |
| `cancelAction` | ✔ | `POST /actions/:id/cancel` | permission of the original operation | `{ id, reason }` → `Action` |
| `queryMeasures` | | `GET /measures` | `events:report` | `MeasureQuery` → `MeasureReport` |
| `getSettings` | | `GET /settings` | `events:configure` | `{}` → `{ values, revision, sources }` |
| `changeSettings` | ✔ | `POST /settings` | `events:configure` | `{ set }` → `{ values, revision }` |
| `getOperationalStatus` | | `GET /status` | `events:operate` | `{}` → `Readiness` plus redacted queue, lag and job counts |
| `runDueAction` | ✔ | — | `events.worker:run` | `{ limit? }` → `Action` |
| `receivePeerReceipt` | ✔ | — | `events.source:intake` | `PartnerAcknowledgement & { partner }` → `CoordinationItem` |
| `receiveSourceEvent` | ✔ | — | `events.source:intake` | `SourceNotice` → `{ disposition: 'accepted'\|'duplicate'\|'quarantined' }` |

```ts
type EventsOperation = keyof EventsService
interface SourceNotice { eventId: ID; source: Ref; type: string; schemaVersion: number; revision: string; occurredAt: Instant; effectiveAt: Instant; evidence: Ref }
```

`reason` is a `Reason`, except in `resolveCoordination`, where it is a closure note of at most 1000 characters. The `previewDigest` of a series operation comes from `previewSeries` (with `action: 'cancel'` and the current intent for `cancelSeries`); every other `previewDigest` comes from `assessChangeImpact` for that change. `previewImport` is a command because it stages input. `createEvent` defaults every omitted field from settings: empty lists, `plain`, restricted visibility.

## Lifecycle and rules

### States

| Record | Transition | Guard |
|---|---|---|
| Event lifecycle | `draft` → `active` | first successful publication |
| | `active` → `cancelled` | `cancelEvent`; cancels every non-terminal occurrence atomically; concluded ones stay concluded |
| | `active` → `concluded` | every occurrence terminal and at least one concluded |
| | `draft` → `cancelled` or `concluded` | the same checks; visibility stays restricted |
| Publication | `unpublished` or `withdrawn` → `published` | publication prerequisites |
| | `published` → `withdrawn` | authorised; does not cancel activity or bookings |
| Occurrence | `scheduled` → `scheduled` | reschedule |
| | `scheduled` → `postponed`, `cancelled` | authorised with reason |
| | `scheduled` → `concluded` | after its end |
| | `postponed` → `scheduled`, `cancelled` | a new time, or reason |
| Session | `scheduled` → `cancelled` | authorised with reason |
| Series | `active` → `retired` | split or cancellation |

`deleteDraft` and `discardOccurrence` apply only to a record never published, linked or committed externally. `cancelled` and `concluded` are terminal for events, occurrences and sessions: corrections append attributed facts and never resurrect. No new occurrence after a terminal event status. Archive hides a terminal event from default views only; restore changes visibility of the archive, never lifecycle. Other transitions reject `events.invalid-state`.

### Publication

Publishing needs: a title; at least one scheduled occurrence; a valid visibility and, for `group`, an audience; a physical or hybrid place with a place reference or free-text address, and current venue evidence where a reference requires qualification; every required policy, fact and procedure satisfied for this exact revision. A published event accepts further occurrences under the same checks. Withdrawal removes public discovery and public views immediately. Public readers see changed and cancelled status, never a silent replacement. Scheduled publication revalidates everything when due and is never an approval.

A published event's material change — schedule, place, restriction, visibility narrowing, programme session, cancellation or conclusion — needs a reason, and `cancelEvent`, `reviseSeries`, `cancelSeries` and rescheduling a published occurrence need a current `previewDigest`; a missing or outdated one rejects `events.stale-preview`.

### Time and recurrence

- Intervals are half-open and end after start; timed intervals may cross midnight. All-day uses an inclusive start date and exclusive end date in a named zone.
- A single occurrence with a non-existent local time rejects `events.invalid-time`; an ambiguous one needs a fold, which is kept.
- A series repeats in local civil time, keeping elapsed duration for timed and civil days for all-day occurrences. Every daylight-saving gap needs an explicit skip or replacement exception. Monthly and yearly rules use the anchor day and skip dates that do not exist.
- Exactly one of `until` and `count`. `count` is the number of nominal dates before exclusions; additions count against the total limit. Unsupported rules reject `events.invalid-recurrence`.
- `createSeries` materialises every occurrence with a stable ID and recurrence key, atomically. Moving an occurrence keeps its original key; no two active occurrences share a key. `one`, `future` and `all` act on non-terminal occurrences from the `from` key. A `future` change splits the series, keeps identities for matching keys and marks removed published ones cancelled; an ID is never reassigned. No unbounded query expands recurrence.

### Programme and sessions

Items are ordered titled content; a session instantiates an item or stands alone, within its parent occurrence's interval. Sessions may overlap across tracks. Two overlapping sessions with the same track label, where either is exclusive, reject `events.invalid-programme`. `reviseProgramme` replaces the whole bounded list; an omitted item with a scheduled session rejects. No circular hierarchy.

### Restrictions and places

An occurrence restriction may only tighten the event's: a lower ceiling, a later opening, an earlier closing, additional conditions; otherwise `events.restriction-conflict`. A ceiling above a verified venue limit is reported at the venue limit. Payment, membership or subscription never implies a place or admission. A venue answer of `blocked` or `unknown`, or evidence not covering the exact interval and revision, refuses firm publication or rescheduling with `events.venue-unverified`; unrelated drafts are unaffected.

### Changes and coordination

A material change commits Events state, history, operation receipt, evidence intent, one coordination item per bound affected partner and the outbox entry together or not at all. Cancellation remains possible while a partner is unavailable and never implies a release or refund. Each partner decides its own effects; there is no distributed atomicity. Only the partner confirms its outcome: a timeout is `unknown`; read back by the same operation ID before retrying. Newer changes supersede unstarted requests, and stale acknowledgements are recorded and ignored. `resolveCoordination` records `peer-evidence` only with verified evidence; `closed` records an attributed reason and never claims peer success.

### Associations and external authority

An association confers no access or ownership in either direction; the tuple of event, occurrence, source and purpose is unique while linked. Revocation by the source marks it `invalid` without deleting history. Each authority scope has one active master. External proposals pass local validation and access; conflicts are quarantined; duplicate and stale versions are ignored. A cutover freezes writes for the scope, compares snapshots and outstanding changes, verifies the new authority and keeps identities and history; failure stays frozen until one authority is verified.

### Import and export

JSON format `events/1` carries owner, schema version, identifiers, locale, timing, programme, restrictions, permitted references, lifecycle and provenance. ICS follows RFC 5545 for the supported recurrence subset: `VEVENT` with a stable `UID` per occurrence or series, `RECURRENCE-ID` for exceptions, `SEQUENCE` from the published revision, explicit `TZID` or `DATE`, `STATUS`, and `VTIMEZONE` where needed. Unsupported recurrence is flattened into individual entries, never dropped; cancelled published occurrences export as `CANCELLED`. No attendee data, joining links or invitations. Import accepts only supported content, rejects ambiguous zones, alarms, attachments and unsafe links, fetches no URL, previews every row and never overwrites silently: a changed version is a `conflict`. CSV export is UTF-8 with formula-safe cells.

### Atomicity, concurrency and jobs

Competing changes cannot both succeed against one revision. Bulk series changes and event cancellation are atomic. Import is all-or-nothing per event or series with a per-item outcome. Reads use consistent scoped snapshots; cursors bind scope, filters, sort and snapshot and recheck disclosure on every page. Receipts are kept at least `events.retention-days.receipt` and longer while unresolved; after disposal an uncertain command is never replayed blindly. Jobs are checkpointed; cancellation stops only unstarted work. Workers hold renewable bounded leases with no overlapping effect per target, retry transient failures with jittered back-off from 5 seconds to 1 hour for at most 24 hours, then mark intervention required; unknown outcomes are read back first. An interactive call that cannot finish within 5 seconds returns `pending` or `unknown`.

### Scheduled work

| Task | `every` | Does |
|---|---|---|
| `events.due` | `* * * * *` | Due publication, reminders and automatic conclusion, each revalidated |
| `events.recover` | `* * * * *` | Retries coordination and jobs, recovers leases |
| `events.relay` | `* * * * *` | Delivers events and audit evidence |
| `events.retention` | `23 3 * * *` | Expires staged imports, exports and abandoned drafts; raises disposal reviews |

Register `tasks` with the host's one scheduler; where Scheduler is composed, pass them as its contribution with owner `events`. Without `scheduledTasks`, scheduled settings cannot be enabled, and an operator may run `tasks` as bounded maintenance. A missed reminder expires at occurrence start; overdue publication and conclusion revalidate; superseded work does nothing and keeps a receipt. No timer owns event status.

### Caching and discovery

Cache only permitted display projections, keyed by installation, tenant, audience, locale, query and revision, for at most `events.cache-seconds`, invalidated on change and withdrawal. Never cache permissions, firm constraints, joining links, history or decisions.

## Errors

Codes are `events.<suffix>`; message keys are `events.error.<suffix>`; `eventsErrorCatalogue` follows Error Normalisation schema 1. A refusal before commit has no effect; if commit or dispatch is possible the status is `unknown`. Errors never carry secrets, raw dependency messages, hidden identifiers or stack traces; field and limit references appear only where authorised.

| Suffix | Category; retry | HTTP | Meaning |
|---|---|---|---|
| `invalid-input`, `invalid-time`, `invalid-recurrence`, `invalid-programme`, `invalid-restriction`, `invalid-import` | invalid; after correction | 400 | Malformed or ambiguous value |
| `unsupported-format` | invalid; no | 400 | Format or version not supported |
| `limit-exceeded` | invalid; narrow the request | 400 | A bound would be exceeded; nothing is truncated |
| `unauthenticated` | unauthenticated; sign in | 401 | No caller |
| `insufficient-assurance` | forbidden; step up | 403 | Stronger or more recent authentication needed |
| `forbidden` | forbidden; no | 403 or 404 | Denied, absent or invisible; indistinguishable |
| `invalid-state`, `stale-revision`, `stale-preview` | conflict; refresh, then a new action | 409 | State or revision moved |
| `idempotency-conflict` | conflict; no | 409 | Same key, different input |
| `venue-unverified`, `restriction-conflict`, `policy-denied`, `procedure-required` | conflict; after evidence | 409 | Missing evidence, constraint or procedure |
| `external-conflict`, `invalid-provider-evidence`, `feature-disabled` | conflict; reconcile | 409 | Provider or mode disagrees |
| `prerequisite-pending`, `coordination-unknown`, `outcome-unknown` | conflict; poll the action | 202 | Read back before retrying |
| `rate-limited` | throttled; after `Retry-After` | 429 | Admission limit |
| `dependency-unavailable`, `time-untrusted`, `configuration-unavailable`, `audit-unavailable`, `storage-unavailable` | unavailable; same key later | 503 | Required dependency |
| `unexpected` | internal; read back | 500 | Correlation reference only |

## HTTP

Present only with `http: true`, under `/api/events/v1`. The server derives the context from `resolveCaller`; browsers never send tenant, actor or policy. Anonymous reads name the group with the `group` query parameter. Bodies are the method input, including `command`; an `Idempotency-Key` header, if sent, must equal `command.operationKey`. Query filters are encoded query parameters; `GET` changes nothing. Success returns the envelope with `Cache-Control: no-store`, 200, or 201 for a new record; `pending` and durably accepted `unknown` return 202 with `Location: /api/events/v1/actions/{id}`, and an `unknown` without a durable action returns 503. Refusals are RFC 9457 problem details carrying the code, with the statuses above. Never infer an outcome from the status alone. Unknown fields, versions and content types refuse. Command bodies are at most 1 MiB, import content at most `events.import-bytes`. The API gateway enforces required procedures and Events verifies completion again, so a direct call cannot bypass them. `useEvents()` exposes exactly the HTTP methods with the same shapes.

## Events

```ts
type EventType = `events.${'EventCreated'|'EventChanged'|'EventPublished'|'EventWithdrawn'|'OccurrenceScheduled'|'OccurrenceRescheduled'
  |'OccurrencePostponed'|'OccurrenceCancelled'|'OccurrenceConcluded'|'EventCancelled'|'EventConcluded'|'EventRestrictionsChanged'
  |'ProgrammeChanged'|'EventCorrected'|'AssociationChanged'|'EventArchived'|'EventDisposed'|'ProviderAuthorityChanged'|'CoordinationChanged'}`
interface EventEnvelope {
  eventId: ID; type: EventType; version: 1; scope: Scope
  aggregate: Ref; aggregateRevision: string; occurredAt: Instant; effectiveAt: Instant; recordedAt: Instant
  correlationId?: ID; causationId?: ID; actor?: Ref; policy?: readonly Ref[]
  data: { eventId: ID; occurrenceIds?: readonly ID[]; affected?: readonly Ref[]
    previous?: { state?: string; interval?: Interval; restrictionRevision?: string }
    next?: { state?: string; interval?: Interval; restrictionRevision?: string } }
}
```

Each names a committed change. Delivery is at least once and ordered per aggregate; consumers deduplicate by `eventId`, never regress on `aggregateRevision`, and fill gaps by reading Events. Transport custody is not consumer completion. No event carries titles, descriptions, joining links, participant or reservation facts. Events subscribes only to configured partner receipts, association source revocation, policy and authority invalidation and venue constraint changes; each is validated, deduplicated and used to re-evaluate, never to mutate a partner.

### Accountable evidence

```ts
interface EventsAuditFact {
  sourceEventId: ID; type: string; version: 1; scope: Scope; actor: Ref; target: Ref; action: EventsOperation
  outcome: 'attempted'|'denied'|'authorised'|'pending'|'committed'|'failed'|'unconfirmed'
  occurredAt: Instant; correlationId: ID; policy?: readonly Ref[]; procedure?: Ref; revisions?: readonly Ref[]
  facts?: Readonly<Record<string, string>>       // safe classification facts
}
```

`type` is `events.<name>`: each event name above, plus `access-denied`, `protected-read`, `import`, `export`, `procedure-decision`, `manual-intervention`, `authority-cutover`, `privacy-disposition` and `security-control-failed`. Audit custody of the intent is required **before** authority cutover, protected export, exceptional disposition or privileged intervention; refuse if unavailable. Other changes commit the intent atomically with the change and hand it over afterwards; a failed handover leaves it pending, alerts the operator and blocks further affected high-risk actions until reconciled. Events never fabricates a receipt.

### Diagnostics

```ts
interface EventsDiagnostic { eventId: ID; code: string; severity: 'debug'|'info'|'warn'|'error'|'critical'; occurredAt: Instant
  correlationId?: ID; operation: EventsOperation | 'lifecycle'; scopeRef?: Ref; durationMs?: number; retries?: number; result?: string; dependency?: string }
```

Codes `events.<name>`: `validation-rejected` (debug), `revision-conflict`, `coordination-pending`, `lifecycle` (info), `source-stale`, `dependency-unavailable`, `provider-conflict`, `outbox-backlog`, `limit-reached` (warn), `reconciliation-failed`, `persistence-failed`, `time-untrusted` (error), `integrity-violation` (critical). None carries descriptions, links, personal details or credentials.

### Contributions

```ts
interface EventsContributions {
  permissions: readonly { name: EventsPermission; risk: 'low'|'medium'|'high'|'critical'; effect: 'view'|'change'; description: string }[]
  settings: readonly ConfigurationSettingDeclaration[]      // Configuration's published type
  errors: unknown                                           // Error Normalisation catalogue, schema 1
  events: readonly EventType[]; audit: readonly string[]
  tasks: EventsRuntime['tasks']; migrations: readonly { id: string }[]
  help: string; messages: string                            // package resource directories
  policy: readonly Definition[]                             // Policy's published definition type
  sources: { search?: SearchSourceProvider; reporting?: ReportSource; privacy?: SourceOwnerPort }
}
```

## Permissions

Declared to Authorisation as `resource:action`; the owning group is the record's. No role is hard-coded, and creating, membership, parent tenancy, platform administration or payment grants nothing.

| Permission | Risk | Effect |
|---|---|---|
| `events:discover` | low | view permitted schedules, programmes and restrictions |
| `events.joining:read` | medium | view protected joining details |
| `events:create`, `events:edit`, `events:schedule` | medium | change drafts, programme, occurrences and series |
| `events:publish`, `events:cancel`, `events:conclude`, `events:restrict` | high | change; consequential |
| `events:associate` | medium | change links to foreign references |
| `events:history` | medium | view history |
| `events:correct`, `events:archive` | high | change |
| `events:reconcile` | high | change coordination state |
| `events:integrate` | critical | change provider mappings and authority |
| `events:import` | high | change |
| `events:export` | high | view; data leaves Events |
| `events:report` | medium | view measures |
| `events:configure` | high | change settings |
| `events:operate` | high | view redacted status |
| `events.worker:run`, `events.source:intake` | high | change; workload identities only, never a person or browser |

The `AccessResource` `type` is the part of the permission before the colon, and `id` is the record, or the owning group for collection operations. Access is rechecked before every query, command, job unit, export retrieval and delivery; revoked grants stop work in progress. Sensitive cross-tenant delegation, authority cutover, protected export, exceptional disposition and manual intervention need recent phishing-resistant authentication as IAM policy sets, else `events.insufficient-assurance`. Where Policy requires a procedure, Events returns `pending` or `events.procedure-required`, obtains a Workflow outcome bound to the same operation, revision and digest, uses it once and rechecks access. No route bypasses these checks.

### Privacy and security

Rows are isolated by tenant and owning group with transaction-local context and a runtime role that cannot bypass row security. Data is encrypted in transit and at rest, including backups. Events holds no participant or guest contact data. Imports, provider payloads, rich content and URIs are untrusted. No inference through counts, search, suggestions, exports, notifications or cache. Retention follows `events.retention-days` and legal holds; disposal purges derived copies and retracts discovery; Privacy requests reach only Events-owned records and report blocked or partial results. No legal, safety or venue compliance is implied.

### Limits and performance

Tenant defaults are the limits under [Settings](#settings), with 100 items per bulk request, 100 results per page (maximum 200), 10,000 export rows, 5 MiB import, 1 MiB command body and 20 commands a second. Calendar queries span at most 366 days. Reference workload: 100,000 events and 1,000,000 occurrences over ten tenants, 50 concurrent readers and 10 writers; p95 scoped read ≤ 300 ms, single commit ≤ 500 ms excluding external waits, calendar query ≤ 500 ms, bulk acceptance ≤ 2 s; 99% of healthy outbox handoffs within 60 s. Isolation and correctness take precedence.

## Screens

Optional, enabled with `presentation: true`. Each screen uses only the operations above, so a host may replace any. Set a path to `false` in `events.presentation.paths` to omit it, or override wording by message key.

| Path | Purpose | Operations | Help and message family |
|---|---|---|---|
| `/events` | Search, month, week, day and agenda; event cards | `listEvents`, `getOccurrences` | `discover` |
| `/events/:id` | Schedule, status, place, programme, calendar export | `getEvent`, `getProgramme`, `getOccurrences`, `getEventRestrictions`, `exportEventSchedule` | `detail` |
| `/events/manage` | What is next, what needs attention, create | `listEvents`, `queryMeasures`, `listCoordination` | `manage` |
| `/events/manage/:id` | Create and edit, review and publish | event, publication and restriction operations | `editor` |
| `/events/manage/:id/schedule` | Time zones, folds, recurrence preview, one, future or all | occurrence and series operations | `schedule` |
| `/events/manage/:id/programme` | Items, sessions, tracks, keyboard reorder | programme and session operations | `programme` |
| `/events/manage/:id/history` | Timeline, corrections, archive, links | `getEventHistory`, `correctHistory`, archive and association operations | `history` |
| `/events/manage/coordination` | Partner outcomes, retry, intervention | coordination operations, `getAction` | `coordination` |
| `/events/manage/providers` | Mapping, authority, conflicts, cutover | provider operations | `providers` |
| `/events/manage/data` | Import preview, export, measures | import, export, action and measure operations | `data` |
| `/events/manage/settings`, `/events/manage/status` | Effective settings, readiness, backlog | settings and status operations | `settings` |

Components `EventCard`, `EventAgenda`, `EventProgramme`, `EventEditor` and `EventImpacts` embed independently with the same operations. Each takes `context` supplied by the host server binding and an `id` or `filter` prop, and emits `navigate(route)`, `saved(ref)` and `failed(code)`. Participation actions (book, register, buy) are rendered by their owners in the `actions` slot; Events shows no availability, admission or purchase state of its own. No guest token is issued.

Help topics are `events.<family>` plus `events.errors`, `events.permissions`, `events.recovery` and `events.integration` in `help/`; public discovery help is public, management help scoped. Messages are in `i18n/` with a complete en-GB catalogue: `events.ui.<screen>.<element>`, `events.error.<suffix>` and `events.state.<state>`, with typed named parameters `title`, `count`, `limit`, `start`, `end`, `zone`, `field`, `revision`, `actionRef`, `dependencyClass` and `retryAfter`. Missing translations fall back to en-GB; organiser content is never machine-published.

### Interaction and accessibility

Screens use UI components and Theme Manager's theme, meet WCAG 2.2 AA and work by keyboard, touch and assistive technology from 320 to 1920 CSS pixels, including embedded containers, light, dark and high contrast, right-to-left, zoom and reduced motion. Every calendar has a list equivalent; drag is never the only way. Status uses text, not colour alone. Loading, empty, denied, unavailable, stale, conflict, pending, unknown and committed are distinct. Keep safe unsaved input on recoverable failure, show conflicts side by side, confirm destructive and bulk changes with the affected count, and show the source outcome separately from each partner's. A first-time organiser reaches publication review for a one-off event without visiting settings, programme, recurrence or provider screens. Clear protected data on context change and sign-out; put no titles or secrets in URLs.

## Headless surface

Any screen or client must:

- show the event zone, the viewer's zone when different, and all-day dates without invented times;
- distinguish draft, published, withdrawn, postponed, cancelled and concluded;
- never present a ceiling as remaining places, or calendar export as registration;
- show `pending` and `unknown` as such, offer read-back with the same key and block repeat activation;
- supply `expectedRevision` from what the person saw and handle `stale-revision` and `stale-preview`;
- require an explicit `one`, `future` or `all` choice for series changes, with a preview;
- show Events' outcome and each partner's outcome separately;
- meet step-up and procedure requirements rather than hide them.

## You will hit this

- A `Context` you build yourself is refused; use `contextFor`.
- A postponed occurrence still has an `interval` in the facet. Check `state`.
- Publishing needs a scheduled occurrence; a draft may have none.
- Times are local wall times with a zone, not UTC instants. Gap and overlap times need a decision.
- `endDate` for all-day is exclusive: a one-day event ends the next date.
- Creating a session or occurrence needs the parent's `expectedRevision`.
- `group` visibility without an audience is refused.
- Cancelling an event releases no booking and refunds nothing.
- Identifiers Events issues are canonical lower-case UUIDs; operation keys are 1–128 ASCII characters.
- `unknown` is not failure. A new key can duplicate real work.

## Inter-artefact relationships

"Calls" is run-time direction through a host-bound public contract; no row creates a package dependency except where stated. Every call carries the tenant and owning group, is authorised again by the called owner, and on failure never produces a positive result.

| Provider → consumer | Interface; information (owner) | Permission or trust | When unavailable or failing; ordering |
|---|---|---|---|
| IAM Integration → Events | `resolveCaller`, `decide`; trusted caller and decision (IAM) | Server-resolved | Refuse; rechecked at commit and disclosure |
| Clock → Events | `ClockInstance`; instant and zone rules (Clock) | None | Refuse time-dependent writes |
| UUID Generator → Events | `generateUuid`; identifiers | Library | Refuse allocation |
| Error Normalisation → Events | Catalogue schema 1 | Library dependency | Generic safe error |
| Configuration → Events | Effective settings (Configuration stores; Events means) | Registered service | Refuse affected changes |
| Audit ← Events | Evidence assertion (Events); receipt (Audit) | Registered source | As [Accountable evidence](#accountable-evidence) |
| Logging ← Events | Diagnostics | Registered source | Bounded fallback; outcome unchanged |
| Message Queue ← Events | Committed event envelope (Events); custody | Registered producer | Outbox retained; per-aggregate order |
| Location, Facility, Asset → Events | Place and venue qualification (source owner) | Source read permission | Firm use refused; evidence expires |
| Policy, Workflow → Events | Evaluation and procedure outcome | Registered definitions | Governed change refused or pending |
| Booking → calls Events | `BookingEventsFacet`; occurrence, programme, restriction (Events) | `events:discover` | Booking creates no capacity; reads back after changes |
| Events → Booking and other partners | `CoordinationPartner`; change request (Events), outcome (partner) | Registered consumer service | Pending or unknown; source commit stands; revision-ordered |
| Attendance ← Events | `activitySource`; activity facts (Events) | Registered service | `unknown`, never permission; `sourceSequence` increases |
| Checkout, Enrolment, Course, Assessment, Membership, Gaming, Subscription and other domains → call Events | Queries, associations and events (Events) | `events:discover`, `events:associate` | Their operations decide; Events implies no entitlement |
| Scheduler or host → triggers Events | `tasks` | Host | Scheduled features disabled or run as maintenance |
| Notifications ← Events | Notice intent (Events); delivery (Notifications) | Registered purpose | Optional notices lost to delivery status; mandatory flow unavailable |
| Integrations ↔ Events | Connector verification and operations; external facts (remote authority) | Registered connector | External mode unavailable; unknown read back |
| Privacy, Legal Compliance → Events | Rights, holds, qualification | Scoped | Affected processing or disposal refused |
| Content Security, File Library → Events | Safety and file verdicts | Scoped | Rich content or attachments disabled |
| Caching ← Events | Display projections | Namespace | Read the database |
| Search, Reporting, Observability ← Events | Source contributions and redacted status | Their scoped grants | Native queries unaffected |
| UI, Theme Manager, Help, Localisation → presentation | Components, theme, resources | None | Headless use unaffected |

Order of composition: database and migrations; identity, access, time, identifiers, configuration, audit, diagnostics and transport; venue and policy providers; Events; then partners and consumers. Events needs no consumer to compose or initialise, and no required dependency leads back to Events.

## Provider and consumer reconciliation

Reconciled against the providers' and consumers' published `CONTRACT.md` files (see [RESOURCES.md](RESOURCES.md)). These are target contracts: an adapter is accepted only against the implemented counterpart. Every mapping fails closed. Where a provider's `Ref` names its origin `source`, the adapter maps it to `owner`; where a provider omits `installationId`, the adapter takes it from composition.

### Providers

| Port | Published operations | Mapping and rules |
|---|---|---|
| `resolveCaller`, `decide` | IAM Integration `SharedIAM` | `Caller` is the subset Events reads. Until IAM Integration publishes combined ports, the host binds Authentication and Authorisation to the same shapes and refuses when a field cannot be established |
| Permission declarations | Authorisation `registerPermissions` | `owner: 'events'`; names, risk and effect as above; tenant scope, and installation too for `events:operate`; public eligibility only for `events:discover`; `delegable` except workload and `critical` permissions |
| `clock` | Clock `createRequiredClock` instance | Supplies the listed operations. Clock publishes no assurance or rule-set identifier: the host supplies `assurance` from Infrastructure's time evidence and `zoneRules` from its runtime |
| `configuration` | Configuration `resolveScopeEffective`, `requestChange` | `atomicRequired: true`; installation maps to platform scope; change uses `requestId` = `operationKey`; `accepted` and `pending` are `pending`; `unknown` is reconciled by the same request |
| `audit` | Audit `submit`, `reconcileReceipt` | `type: 'events.<name>'`, `version: 1`; `sourceEventId` stable across retries |
| `diagnostics` | Logging `submit` | Register each code; the host supplies classification, purpose, retention and disclosure references |
| `events` | Message Queue `ProducerTransport` | Producer `events`; `eventId`, type, `schemaVersion: 1`, times, outbox checkpoint; the adapter supplies `verifyCommitted` and `checkpoint` |
| `policy` | Policy `registerDefinitions`, `evaluatePolicy` | Definition `events.event-transition`, outcomes `allow` and `refuse`, facts from `PolicyFacts`; only a resolved allow, or confirmed absence, permits |
| `workflow` | Workflow `requestApproval`, `getOutcome` | Source binding from `ProcedureBinding`; only an approved, current outcome is `completed` |
| `venue` (spaces) | Facility `qualifySpace`, `listRestrictions` | `eligible` only with complete coverage of the interval; `capacityLimit` is site suitability. See [Not yet resolvable](#not-yet-resolvable) |
| `venue` (asset resources) | Asset `listRestrictions` | Permission `asset:read`; filter `state: 'active'` and `during` the interval, reading every page. Any restriction is `blocked`; a failure or coverage other than `complete` is `unknown`; otherwise `eligible`. Asset supplies no capacity limit, and allocation stays with Asset and Booking |
| `venue` (place facts) | Location `getPlace` | Verifies the reference and supplies display facts; never a suitability claim |
| `notices` | Notifications `submitNotice` | Purpose is the event type; idempotency key the notice `eventId`; recipients are the named audience; accepted custody is not delivery |
| `connectors` (outbound) | Integrations qualified provider operation facet: `getOperationCapabilities`, `submitProviderOperation`, `getAttempt`, `reconcileAttempt` | A `verified` disposition is `committed` and `refused` is `rejected`; `pending` and `unknown` are read back. See [Not yet resolvable](#not-yet-resolvable) |
| `connectors` (verification) | Integrations domain evidence delivery facet `getReceipt` | `verified` only when the evidence's connection, `remoteRef` and `remoteRevision` match, `assurance` is `verified` and `freshnessUntil` has not passed |
| `content` | Content Security `getEligibility`, `requestAssessment` | See **Content Security** below |
| `constraints` | Legal Compliance `holds`, `qualify` | Any current hold refuses disposal; restricted or unknown refuses processing |
| `cache` | Caching `CacheHandle` | Namespace `events.display` |

**Content Security.** `/adapters` exports `contentSecurityContent(service, options)`, which satisfies `content`. `options` supplies what only the host holds: the content format code, `applicabilityRef`, `disclosureRef` and a transfer grant for inspection. The material is the markup of `subject` at its revision, identified by `digest`, at stage `exposure` with the port's `audience`. The adapter calls `getEligibility` and, where evidence is `missing` or `stale`, `requestAssessment` with a `stream` inspection. `safe` is `true` only for a `satisfied`, complete, unflagged and `current` decision that has not expired; a flagged or incomplete decision is `false`, and an assessment still running is `unknown`.

**Integrations evidence.** `/adapters` exports `eventsEvidenceDestination(runtime, { caller })`, which implements Integrations' `Destination.deliverEvidence` through `proposeExternalEventChange`; `caller` is the registered connector service, holding `events:integrate` and Integrations' `evidence.receive`. Events publishes operation `events.external-change`, `schemaVersion` `'1'`, whose `data` is `{ change, baseLocalRevision? }` with the types of `ExternalProposal`; `connection`, `remoteRef`, `remoteRevision` and `evidence` supply the other fields. Delivery needs a tenant scope with a group, `assurance` `verified` and unexpired `freshnessUntil`; anything else, and an unknown operation or schema, is `rejected`. `committed`, `pending` and `duplicate` dispositions are `accepted`, `conflict` is `conflict`, `stale` is `rejected`, and an uncertain outcome is returned as `unknown`.

### Consumers

**Booking.** `/adapters` exports `bookingEvents(runtime)`, which satisfies Booking's `events.qualify` provider call. `resource` names an Events `event`, `occurrence` or `session`. The adapter reads the occurrence and its restrictions at the interval's start through `contextFor` with the request's caller. `permitted` is `true` only if the occurrence is `scheduled`, restriction `permitted` holds, the requested interval lies within the occurrence (or session) and outside closures, and `quantity` does not exceed any ceiling; a verified failure is `verified` with `permitted: false`. `capacityCeiling` is copied when present, `factType` is `events.participation`, `sourceRevision` is `activity.revision`, and a different `expectedSourceRevision` is `refused`. Unavailable or unknown stays `unknown`. `bookingSourceChange(event)` converts restriction, reschedule and cancellation events to Booking's `SourceChange` with `source: 'events'` and `sourceSequence` from `activity.sequence`.

**Attendance.** `attendanceActivitySource(runtime, { caller })` satisfies Attendance's `activitySource` for `owner: 'events'`, `type: 'event'`, `sourceId` the event ID and `occurrenceId` the occurrence ID (optional only when the event has exactly one). `scheduled` and `concluded` map to `current`, `cancelled` event or occurrence to `cancelled`, postponed, hidden or unverifiable to `unknown`. `sourceRevision` and `sourceSequence` are `activity`; `window`, `zone` and scheduled sessions as `segments` follow; `owningGroupId` is the owning group. Events provides no `sourceStanding`: it holds no participant eligibility.

**Search, Reporting, Privacy.** `contributions.sources` implements Search's `SearchSourceProvider` (permitted title, summary, category, date, place, locale and status only; withdrawal suppresses), Reporting's `ReportSource` (the measures of `queryMeasures`, with occurrences counted by start in a half-open period, changes by effective time, durations clipped to the period; no attendance, revenue or places) and Privacy's `SourceOwnerPort`.

**Checkout.** Events owns no offer, price, admission or commitment, so it is neither a proposal source nor a commitment owner for Checkout and receives no Checkout result. The owner of a ticket or place offer builds the proposal, referring to the Events occurrence and reading it through the queries above.

**Other consumers.** Enrolment, Course, Assessment, Membership, Gaming and Subscription publish no Events-specific port. They call the queries above, link with `linkDomainReference` and consume events. Their contracts must conform to this one.

### Not yet resolvable

| Item | What is missing | Until then |
|---|---|---|
| Attendance activity scope | `activitySource` passes no tenant or caller | The adapter reads under its registered service identity; Attendance must reject an `owningGroupId` outside the caller's tenant, or add an optional caller argument |
| Facility admission | Facility publishes `qualifySpace` and `listRestrictions` only in its Booking-facing facet and does not name Events as a caller | Space-backed firm operations refuse `events.venue-unverified` |
| Integrations outbound admission | Provider operations are published only in the Booking-facing facet | External synchronisation cannot activate; verified inbound evidence is accepted |
| Attachment verdicts | No published operation resolves a file reference to usability: File Library keeps no records, and Content Security needs the exact material facts | Attachments stay disabled |
| IAM Integration combined ports | Published for other consumers | Host binds member ports as above |
| Booking's dependency record | Booking lists the Events provider version as unpublished | Booking records this contract when it next changes |

## Composition, lifecycle and recovery

`initialise` verifies contract compatibility, schema version, runtime role, settings declarations, required providers and time, recovers pending actions, outbox and leases, and only then admits writes; an unready feature stays unavailable. `shutdown` stops admission, checkpoints jobs and releases leases; the host closes its pool. Maintenance permits reads only while current disclosure can be established. Recovery targets for a supported deployment: recovery point at most 15 minutes, recovery time at most 4 hours. Restore into isolation, reapply holds and erasures, reconcile revisions, outbox, receipts and partner outcomes before reopening writes, and quarantine inconsistent scopes.

## Compatibility, versioning and deprecation

Typed operations, HTTP routes, event schemas and the import format are versioned. Compatible changes add optional fields, operations, events, codes or reasons; consumers tolerate these and treat unrecognised states as not usable. Removing, renaming, narrowing or changing meaning needs a new major version, a migration note and an overlap period, preserving identities, history and receipt semantics. Incompatible providers are refused before activation. The Booking-facing types and method signatures are unchanged from the earlier 1.0.0-target proposal. This version states that `Context` comes from `contextFor` and the permission is `events:discover`.

## Contract-conformant substitutes

```ts
function createEventsSubstitute(seed?: {
  events?: readonly EventView[]; occurrences?: readonly OccurrenceView[]; sessions?: readonly SessionView[]
  restrictions?: readonly RestrictionDetail[]; now?: () => Instant; decide?: EventsBindings['decide']
  faults?: Partial<Record<EventsOperation, 'rejected'|'pending'|'unknown'|'unavailable'>>
}): Pick<EventsRuntime, 'service'|'contextFor'|'tasks'> & { published(): readonly EventEnvelope[] }
```

It refuses to start outside test configuration. A substitute, supplied or hand-written from this document, must show: refusal of forged contexts; tenant, group and audience isolation without disclosure; the public projection; the state transitions; draft, publish, withdraw and republish; DST gap and overlap handling; stable series identities; restriction tightening and `permitted: false`; postponed intervals; same-key replay and changed-input conflict; stale revision and preview; `pending`, `unknown` and read-back; partner `unknown` without loss of the source change; and no success while a required provider is absent. It is not evidence of persistence or provider acceptance.

## Consumer obligations

Resolve callers on the server; use only public imports; keep one stable operation key per intent; reconcile before retrying; check `state`, `permitted`, `validUntil` and revisions before relying on a fact; store references and receipts, not a second schedule; deduplicate events and read back after gaps; treat ceilings as limits, not availability; and never report another owner's success as an Events success or the reverse.

## Acceptance and verification

Acceptance requires, with real PostgreSQL and conforming providers:

- every operation, HTTP mapping, type, transition, setting, permission, error, event, task, screen and contribution above;
- a native one-off and a multi-day parallel, all-day and hybrid event through draft, publish, change, withdraw, republish, conclude and archive, with no optional partner or screen;
- weekly series across a daylight-saving gap and overlap, monthly missing dates, exceptions and stable identities for one, future and all changes, with terminal records unchanged;
- competing revisions, duplicate keys, stale previews, crash after commit before relay and restore, each with one outcome, history and outbox;
- no cross-tenant or cross-group disclosure by direct call, paging, search, report, export, link or cache; revocation during work; no procedure bypass;
- with a ceiling of 80, a venue limit of 70 and 69 bookings, no claim of 11 places;
- rescheduling with confirmed bookings and cancellation during a partner outage, with peer state separate, duplicates and reordering harmless, and no refund or admission claim;
- JSON and ICS round trips of supported timing, recurrence, exceptions and cancellations, with no silent loss;
- Audit outage and Logging outage separately, unknown commit read-back, stale evidence and missed or overlapping triggers;
- the workload, latency and recovery targets measured;
- a headless consumer and a Nuxt host using only this document within the 50-line ceiling;
- when presentation is selected, accessibility, responsive and visual review of the discovery, creation, programme, recurrence, cancellation and recovery journeys, approved by the owner.
