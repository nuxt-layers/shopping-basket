# Shopping Basket consumer contract

> **Summary:** the complete public contract of `@nuxt-layers/shopping-basket`: durable, non-binding purchase intent for guests and account holders, with seller-scoped lines, explicit claim and merge, and source-verified checkout conversion. A basket is never a sale, reservation, payment or obligation. A consumer needs no other document.

## Status

| | |
|---|---|
| **Lifecycle** | **Target contract.** No implementation exists; nothing here is evidence of release, verification or operation |
| **Artefact** | `shopping-basket`: capability (service), headless core with optional Nuxt layer and screens |
| **Package** | `@nuxt-layers/shopping-basket` |
| **Contract** | `ShoppingBasket`, version `1.0.0-target` (compatibility version `1`) |
| **Implemented** | Nothing |
| **Released** | No |
| **Verified** | No |
| **Canonical records** | The approved Shopping Basket conceptual design and this contract. The implementation is built from them |
| **Discovery interfaces** | `basket-lifecycle`, `basket-line`, `guest-claim`, `basket-merge`, `checkout-preparation`, `basket-conversion`, `basket-disposition`, `basket-report-source`, `basket-events`, `basket-jobs`, `basket-settings`, `basket-http`, `basket-errors`, `basket-presentation`, `help-resources`, `internationalisation-resources` |

### Ownership

| Basket owns | Owned elsewhere (Basket only consumes it) |
|---|---|
| Selected lines and preferences, holder binding, revisions, expiry, guest possession proof, claim choices, checkout intent snapshots, conversion projections, reconciliation of its own records, its schema and events | Definitions, variants, units (Product); seller and listing standing (Marketplace); prices, discounts, tax, fees, rounding, quotes (Pricing); stock and capacity and holds (Inventory, Booking); confirmation, execution, attempts (Checkout); accepted commitments (Order); payments and financial documents; identity, sessions, access, rights and legal decisions |

Out of scope: wishlists, shared or collaborative baskets, organisational purchasing workspaces, advertising profiles, reminder campaigns, delivery addresses, payment data, long-lived stock holds. No basket state ever creates a sale, reservation, payment or obligation.

## Install

Requires Node and packages as recorded in `toolchain.json`, and PostgreSQL 18. Entry points:

| Export | Contents |
|---|---|
| `@nuxt-layers/shopping-basket` | `createShoppingBasket`, all types (framework independent, server only) |
| `…/contracts` | Types, runtime schemas and constants only; safe in browser code |
| `…/errors` | Error Normalisation catalogue |
| `…/testing` | `createShoppingBasketDouble` (test configuration only) |
| `…/nuxt`, `…/nuxt/server` | Optional Nuxt layer: HTTP adapter, screens, help, messages; its composition call |

One composition call; wiring stays within 50 host lines.

```ts
export type ShoppingBasketOptions = {
  installationId: Id; database: import('pg').Pool
  resolveChannel(channelId: Id): Promise<Channel | null>
  access: AccessPort; policy: PolicyPort; audit: AuditPort
  cryptography: DigestPort
  product: ProductPort; marketplace?: MarketplacePort; pricing?: PricingPort
  inventory?: AvailabilityPort; booking?: AvailabilityPort; checkout?: CheckoutLookupPort
  clock?: { now(): string }; settings?: Partial<Record<string, unknown>> | SettingsPort
  events?: EventSink; diagnostics?: DiagnosticPort; cache?: CachePort
}
export function createShoppingBasket(options: ShoppingBasketOptions): Promise<ShoppingBasket>
export function migrateShoppingBasket(ownerPool: import('pg').Pool): Promise<void>
export const permissionDefinitions: readonly PermissionDeclaration[]
export const settingDefinitions: readonly SettingDeclaration[]
export const auditDefinitions: readonly AuditDeclaration[]
export const diagnosticDefinitions: readonly DiagnosticDeclaration[]
export const errorCatalogue: ErrorCatalogue            // from …/errors
```

The declaration types are under *Declarations*.

```ts
import { createShoppingBasket } from '@nuxt-layers/shopping-basket'

export const basket = await createShoppingBasket({
  installationId: 'shop-installation',
  database: pool,                        // pg-compatible pool, runtime role
  resolveChannel,                        // host's sales channels
  access,                                // decide(caller, permission, resource)
  policy, audit, cryptography,           // rights and holds, evidence, digests
  product,                               // mandatory source
  marketplace, pricing, inventory, booking, checkout, // per selected mode
  settings: { marketplaceEnabled: false },
})
```

In Nuxt, the host extends `@nuxt-layers/shopping-basket/nuxt` and calls `composeShoppingBasket` once in its server composition; the layer's routes and screens use that instance and refuse as unavailable without it.

```ts
// …/nuxt/server
export type ScreenId = 'basket' | 'claim' | 'recovery' | 'privacy' | 'operations' | 'reconciliation' | 'settings'
export function composeShoppingBasket(options: ShoppingBasketOptions & {
  resolveContext(event: unknown): Promise<BasketContext>
}): Promise<ShoppingBasket>
// nuxt.config: shoppingBasket?: { presentation?: boolean; paths?: Partial<Record<ScreenId, string>> }
```
 `createShoppingBasket` rejects an invalid or incompatible composition without activating any operation. Schema migration is a separate owner-role step, `migrateShoppingBasket(ownerPool)`; nothing is destroyed or repaired automatically.

## Settings

The host passes `settings` as static values or binds a `SettingsPort` to Configuration. Each name is registered there as `shopping-basket.<kebab-case name>` through the exported `settingDefinitions`. No environment variable is read. Effective values: installation floors and maximums and legal or Privacy constraints override tenant values, which override permitted channel restrictions; there is no account override. A missing or invalid required value refuses the affected operation (`INVALID_CONFIGURATION`). Each operation records the policy revision it used and revalidates restrictive changes at commit. A lower limit blocks additions but never truncates existing intent.

| Name | Default | Permitted values and effect |
|---|---|---|
| `guestEnabled` | `true` | A scope may disable guests |
| `marketplaceEnabled` | `false` | Requires the Marketplace and Pricing sources |
| `presentation` | `true` | Enables the optional screens |
| `guestInactivityDays` | `30` | 1–30; a shorter legal limit prevails |
| `accountInactivityDays` | `90` | 1–90; a shorter legal limit prevails |
| `closedRetentionDays` | `7` | 0–30; holds and unresolved evidence excepted |
| `proofLifetimeHours` | `720` | 1–720; never past basket expiry |
| `claimValidityMinutes` | `10` | 1–30; earlier source expiry wins |
| `preparationValidityMinutes` | `15` | 1–30; earlier source expiry wins |
| `maxLines` | `100` | 1–100 |
| `maxSellers` | `10` | 1–10; fixed at 1 in a single-seller channel |
| `maxQuantityPerLine` | `"1000"` | Positive decimal ≤1000000; a stricter source limit wins |
| `maxActiveBasketsPerTenant` | `100000` | 1–1000000, within approved capacity |
| `maxGuestCreatesPerHour` | `20` | 1–100, per holder or rate-limited origin |
| `maxCommandsPerMinute` | `60` | 1–120, per holder or rate-limited origin |
| `idempotencyDays` | `7` | 1–30; unresolved or replayable conversion keys are never pruned |
| `sourceTimeoutMs` | `2000` | 100–5000; a whole refresh or preparation is ≤5000 |
| `expiryIntervalMinutes` | `15` | 1–60 |
| `reconcileIntervalMinutes` | `5` | 1–30 |
| `externalExchangeEnabled` | `false` | Needs an approved provider and policy |
| `publicProjectionCacheEnabled` | `false` | Needs an approved cache and policy; public product projections only |

No account-specific, proof, access or checkout fact is ever cached across callers.

## Host passes

### Shared inputs

| Input | Required | Shape and duty |
|---|---|---|
| `installationId` | Yes | Trusted installation identity |
| `database` | Yes | `pg`-compatible pool with a scoped runtime role. Basket opens its own connections and owns schema `shopping_basket`; the host never reads its tables |
| `resolveChannel` | Yes | Server-side channel lookup, never from a request body |
| `access` | Yes | `AccessPort`, bound to Authorisation; fails closed |
| `policy` | Yes | `PolicyPort`, bound to Privacy and Legal Compliance decisions |
| `audit` | Yes | `AuditPort`, bound to Audit intake |
| `cryptography` | Yes | `DigestPort`, bound to Cryptographic with the host's policy and authority |
| `product` | Yes | `ProductPort` |
| `marketplace`, `pricing`, `inventory`, `booking` | Per mode | Source ports; required when the mode or the line needs them |
| `checkout` | No | Attempt-reconciliation lookup only |
| `clock` | No | `{ now(): string }`; default Clock's system clock |
| `settings` | No | Values or `SettingsPort`; defaults above |
| `events` | No | `EventSink`, bound to Message Queue when distributed delivery is selected; the local outbox always exists |
| `diagnostics` | No | `DiagnosticPort`, bound to Logging |
| `cache` | No | `CachePort`, public product projections only, when enabled |

The HTTP adapter also needs `resolveContext(event) → Promise<BasketContext>`, which supplies the trusted caller, channel and correlation. UUID Generator and Error Normalisation are package dependencies, not host inputs. A missing required provider refuses the affected operation; Basket never substitutes a default price, availability, identity or decision.

### Common types

```ts
export type Id = string                // opaque, 1–128 characters
export type Uuid = string              // canonical lowercase UUID
export type Instant = string           // UTC RFC 3339 with milliseconds
export type Decimal = string           // canonical; ≤12 integral and ≤6 fraction digits
export type Code = string              // token, ≤96 characters
export type Revision = number          // positive safe integer
export type SourceRef = { owner: Code; id: Id; revision?: string }

export type ErrorCode =
  | 'INVALID_REQUEST' | 'INVALID_REFERENCE' | 'INVALID_QUANTITY'
  | 'INVALID_OPTIONS' | 'INVALID_SELECTION' | 'UNSUPPORTED_VERSION'
  | 'AUTHENTICATION_REQUIRED' | 'ACCESS_DENIED' | 'RESOURCE_UNAVAILABLE'
  | 'BASKET_EXPIRED' | 'STATE_CONFLICT' | 'REVISION_CONFLICT'
  | 'REPLAY_CONFLICT' | 'CLAIM_CONFLICT' | 'SOURCE_CHANGED'
  | 'SOURCE_WITHDRAWN' | 'SOURCE_UNAVAILABLE' | 'AUTHORITY_UNAVAILABLE'
  | 'POLICY_UNAVAILABLE' | 'TIME_UNAVAILABLE' | 'CHECKOUT_UNCERTAIN'
  | 'COMMIT_UNCERTAIN' | 'CONVERSION_CONFLICT' | 'RETENTION_HELD'
  | 'RATE_LIMIT_EXCEEDED' | 'CAPACITY_EXCEEDED' | 'INVALID_CONFIGURATION'
  | 'PERSISTENCE_UNAVAILABLE' | 'AUDIT_UNAVAILABLE' | 'INTEGRITY_FAILED'
  | 'INTERNAL_FAILURE'
export type BasketPermission =
  | 'shopping-basket.guest:establish' | 'shopping-basket:read' | 'shopping-basket:edit'
  | 'shopping-basket:prepare' | 'shopping-basket:claim' | 'shopping-basket.conversion:record'
  | 'shopping-basket:reconcile' | 'shopping-basket.privacy:export' | 'shopping-basket.privacy:erase'
  | 'shopping-basket.privacy:manage' | 'shopping-basket:operate' | 'shopping-basket:report'
  | 'shopping-basket.settings:read' | 'shopping-basket:maintain' | 'shopping-basket:relay'

export type BasketCaller =
  | { kind: 'account'; installationId: Id; tenantId: Id; subjectId: Id; personalGroupId: Id
      sessionId: Id; authenticatedAt: Instant; validUntil: Instant
      assurance: { level: 'aal1' | 'aal2'; phishingResistant: boolean } }
  | { kind: 'workload'; installationId: Id; tenantId: Id | null; principalId: Id; validUntil: Instant }
  | { kind: 'public'; installationId: Id }          // guest or anonymous

export type Channel = { channelId: Id; tenantId: Id; locale: string; market?: Code }
  & ({ mode: 'single-seller'; seller: SourceRef } | { mode: 'marketplace'; venue: SourceRef })

export type BasketContext = {
  caller: BasketCaller
  channelId?: Id                      // required for holder and guest operations
  guestProof?: GuestProofSecret       // server-side only; taken from protected transport
  correlationId: Uuid
}
export type GuestProofSecret = string // secret; 32 random octets, base64url; never logged or stored
```

Tenant, holder and scope are resolved from `caller` and `channelId`; operational and workload calls without a channel are confined to the caller's authorised tenant scope. A personal basket is private to the account in its own personal ownership context; membership, organisation, seller or operator status grants nothing.

### Ports

Ports are Basket-owned adapters. The host, or each provider's published composition, maps them to that provider's contract. Every port call carries an `AbortSignal` bounded by `sourceTimeoutMs`; a timeout, fault or malformed answer is `unavailable`, never success.

```ts
export type Scope = { installationId: Id; tenantId: Id; channelId: Id }

export interface AccessPort {
  decide(caller: BasketCaller, permission: BasketPermission, resource: BasketResource):
    Promise<{ allowed: boolean; reason: 'allowed' | 'denied' | 'step-up' | 'unavailable' }>
}
export type BasketResource = {
  owner: 'shopping-basket'; type: string; id: Id        // type = permission name before ':'
  scope: { tenantId: Id | null; groupId?: Id }
  facts: { channelId?: Id; holderKind?: 'guest' | 'account'; sellerId?: Id }
  publicEligible: boolean
}

export interface DigestPort {              // Cryptographic profile sha256-v1
  generate(bytes: Uint8Array, context: DigestContext): Promise<{ digest: string } | { status: 'unavailable' }>
  verify(bytes: Uint8Array, digest: string, context: DigestContext): Promise<'match' | 'mismatch' | 'unavailable'>
}
export type DigestContext = { scope: Scope; purpose: 'guest-proof' | 'command'; resourceId: Uuid }

export interface PolicyPort {
  decide(request: { scope: Scope; holderKind: 'guest' | 'account'; subjectId: Id | null
      action: 'retain' | 'restore' | 'export' | 'erase' | 'hold' | 'release'; basketId?: Id; authorityRef?: Id }):
    Promise<{ outcome: 'permitted' | 'refused' | 'held' | 'unknown'; policyRevision: string
      holdRef?: Id; maximumRetentionDays?: number }>
}

export interface AuditPort {
  submit(fact: AuditFact): Promise<{ status: 'accepted' | 'duplicate' | 'refused' | 'unknown'; receiptRef?: Id }>
  reconcile(sourceEventId: Uuid): Promise<{ status: 'accepted' | 'duplicate' | 'refused' | 'unknown'; receiptRef?: Id }>
}
export type AuditFact = {
  sourceEventId: Uuid
  type: `shopping-basket.${'claim' | 'privileged-access' | 'access-denied' | 'checkout-recovery'
    | 'disposition' | 'hold-change' | 'policy-override' | 'restore' | 'integrity-incident'}`
  outcome: 'attempted' | 'committed' | 'rejected' | 'unknown'
  scope: Scope; actorKind: BasketCaller['kind']; assurance?: 'aal1' | 'aal2'
  target: { type: Code; id: Id; revision?: Revision }
  policyRevision?: string; occurredAt: Instant; observedAt: Instant; correlationId: Uuid
}

export type Evidence = {
  status: 'current' | 'changed' | 'withdrawn' | 'unavailable' | 'unknown'
  sourceId: Id; sourceRevision: string; observedAt: Instant; validUntil?: Instant
}
export type Selection = {
  lineKey: Id; seller: SourceRef; product: SourceRef; variant?: SourceRef
  listing?: SourceRef; offer?: SourceRef
  options: readonly { optionId: Id; valueId: Id }[]; quantity: Decimal; unitCode: Code
  fulfilment?: Fulfilment
}
export type Fulfilment = { method: 'delivery' | 'collection' | 'digital' | 'service'; option?: SourceRef }

export interface ProductPort {
  validate(scope: Scope, selections: readonly Selection[], purpose: 'basket' | 'checkout-preparation',
    signal: AbortSignal): Promise<readonly (Evidence & {
      lineKey: Id; configurationKey?: string; increment?: Decimal; maximum?: Decimal
      availabilitySource: 'inventory' | 'booking' | 'none'; label?: string; reasons: readonly Code[] })[]>
}
export interface MarketplacePort {
  check(scope: Scope, selections: readonly Selection[], signal: AbortSignal):
    Promise<readonly (Evidence & { lineKey: Id; reasons: readonly Code[] })[]>
}
export interface PricingPort {
  quote(scope: Scope, request: { subjectId: Id | null; kind: 'indicative' | 'firm'
      lines: readonly Selection[]; promotionCode?: Code }, signal: AbortSignal):
    Promise<readonly SellerAmounts[]>
}
export interface AvailabilityPort {          // inventory and booking each implement this
  observe(scope: Scope, selections: readonly Selection[], signal: AbortSignal):
    Promise<readonly (Evidence & { lineKey: Id; availability: 'available' | 'unavailable' | 'unknown'
      hold?: { ref: SourceRef; expiresAt: Instant } })[]>
}
export interface CheckoutLookupPort {
  status(scope: Scope, request: { preparationId: Uuid; correlationId: Uuid; checkout?: CheckoutRef
      lines: readonly { lineId: Uuid; lineVersion: Revision; seller: SourceRef }[] }, signal: AbortSignal):
    Promise<
      | { status: 'attached'; receipt: AttachReceipt }
      | { status: 'settled'; receipt: ConversionReceipt }
      | { status: 'confirmed-absent'; sourceRevision: string; observedAt: Instant }
      | { status: 'pending' | 'unknown' }>
}
export interface EventSink {
  handoff(event: BasketEvent): Promise<{ status: 'accepted' | 'duplicate' | 'refused' | 'unknown' }>
}
export interface SettingsPort {
  resolve(scope: Scope, names: readonly string[]):
    Promise<{ values: Readonly<Record<string, unknown>>; revision: string }>
}
export interface DiagnosticPort { submit(diagnostic: BasketDiagnostic): void }
export type BasketDiagnostic = {
  code: `shopping-basket.${string}`; severity: 'info' | 'warn' | 'error' | 'fatal'; at: Instant; correlationId: Uuid
  scope?: Scope; operation: OperationName; outcome: 'succeeded' | 'refused' | 'failed' | 'unknown'; latencyMs?: number
}
export interface CachePort {                 // never proof, access, checkout or personal data
  read(key: string): Promise<{ value: unknown; revision: string } | null>
  write(key: string, entry: { value: unknown; revision: string }, ttlSeconds: number): Promise<void>
}
```

`SellerAmounts` is defined under *Views*. Source ports never reserve stock, redeem a promotion or create a commitment. Product text stays source-owned.

### Dependencies and ownership of each relationship

| Provider | Basket sends → receives | When absent or unavailable |
|---|---|---|
| Authentication and Identity (through the host's caller) | Nothing → verified account, session, assurance, standing | Account operations refuse; no sign-in is implemented by Basket |
| Authorisation | Caller, permission, resource → decision | Every affected operation refuses (`AUTHORITY_UNAVAILABLE`) |
| Clock | Nothing → current instant | `TIME_UNAVAILABLE` |
| UUID Generator, Cryptographic, Error Normalisation | Identifier requests, proof bytes, failure codes → UUIDs, digests, safe projections | Affected allocation or verification refuses |
| Product (required for new lines and preparation) | Selections → definition, unit, increment, status | New references refused; stored intent kept |
| Marketplace (marketplace channels) | Venue, seller, listing → participation and listing status | Affected lines blocked |
| Pricing (priced mode) | Seller-grouped selections → quoted amounts | Amounts shown unknown, never zero; preparation blocked where a price is required |
| Inventory, Booking (as applicable) | Selections → availability, existing holds | Affected lines blocked from preparation |
| Audit | Evidence facts → custody receipt | Gated actions refuse or hold (`AUDIT_UNAVAILABLE`); routine facts retried from the outbox |
| Privacy, Legal Compliance | Scope and action → decision, holds, retention | Affected disclosure or disposal refuses (`POLICY_UNAVAILABLE`) |
| Checkout, Order | Host submits the pinned intent; verified receipts return through `attachCheckout` and `recordConversion`; optional lookup by `CheckoutLookupPort` | Unresolved work is retained; a purchase is never submitted or retried |
| Configuration, Scheduler, Message Queue, Logging, Observability, Caching, Theme Manager, UI, Help, Localisation, Integrations | Settings, due tasks, events, diagnostics, redacted health, public projections, presentation; mapped exchange through the same commands | Feature degrades as stated in this contract; committed state is never lost |
| Reporting, Privacy (as consumers) | They pull `reportSource` and `privacySource` | Basket is unaffected |

The only Basket → Checkout call is the optional lookup; Checkout never calls Basket to obtain intent or complete a lookup, so no cycle exists.

## Client and server functions

`createShoppingBasket(options): Promise<ShoppingBasket>`. All operations are server-side, take a `BasketContext`, and return `Promise<Result<T>>`; no operation throws for an expected failure.

```ts
export type Result<T> = { ok: true; value: T } | { ok: false; error: BasketError }
export type BasketError = {
  code: ErrorCode; category: 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict'
    | 'throttled' | 'unavailable' | 'internal'
  retry: 'no' | 'conditional' | 'unknown'
  effect: 'none' | 'committed' | 'unknown'
  messageKey: `shopping-basket.error.${ErrorCode}`; correlationId: Uuid
  currentRevision?: Revision          // REVISION_CONFLICT, to an authorised caller only
  alternatives?: readonly Uuid[]      // equivalent line IDs on add conflict
  retryAfterSeconds?: number          // throttled
}

export type Command = { idempotencyKey: string }                       // 1–128 characters
export type Mutation = Command & { basketId: Uuid; expectedRevision: Revision }
export type LineTarget = { lineIds: readonly Uuid[] } | { selected: true } | { all: true }  // ≤100 IDs
export type NewSelection = Omit<Selection, 'lineKey' | 'seller' | 'quantity' | 'unitCode'> & { seller?: SourceRef }

export interface ShoppingBasket {
  establishGuestProof(c: BasketContext): P<{ proof: GuestProofSecret; expiresAt: Instant }>
  createOrRestoreBasket(c: BasketContext, i: Command): P<{ basket: BasketView; created: boolean; proofRotation?: ProofRotation }>
  acknowledgeGuestProof(c: BasketContext, i: { rotationRef: Uuid }): P<Receipt>
  getBasket(c: BasketContext, i: { basketId: Uuid }): P<BasketView>
  listBaskets(c: BasketContext, i: { status?: BasketStatus; cursor?: string; limit?: number }): P<Page<BasketView>>

  addLine(c: BasketContext, i: Mutation & { selection: NewSelection; quantity: Decimal; unitCode: Code
    selected?: boolean; fulfilment?: Fulfilment; promotionCode?: Code; targetLineId?: Uuid }): P<BasketView>
  updateLine(c: BasketContext, i: Mutation & { lineId: Uuid; quantity?: Decimal; unitCode?: Code
    selected?: boolean; fulfilment?: Fulfilment | null; promotionCode?: Code | null }): P<BasketView>
  removeLines(c: BasketContext, i: Mutation & { target: LineTarget }): P<BasketView>
  refreshBasket(c: BasketContext, i: Mutation & { target: LineTarget }): P<{ basket: BasketView; facts: readonly LineFact[] }>

  previewClaim(c: BasketContext, i: Command): P<ClaimPreview>
  confirmClaim(c: BasketContext, i: Command & { previewId: Uuid; guestRevision: Revision; accountRevision?: Revision
    strategy: 'keep-account' | 'replace' | 'merge'; choices: readonly ClaimChoice[]
    includeLineIds?: readonly Uuid[]; acknowledgedRefusedLineIds: readonly Uuid[] }): P<{ receipt: Receipt; basket: BasketView }>
  cancelClaim(c: BasketContext, i: Command & { previewId: Uuid }): P<Receipt>

  prepareCheckout(c: BasketContext, i: Mutation & { target: { lineIds: readonly Uuid[] } | { sellerIds: readonly Id[] } | { selected: true } }): P<Preparation>
  getPreparation(c: BasketContext, i: { preparationId: Uuid }): P<Preparation>
  attachCheckout(c: BasketContext, i: Command & { preparationId: Uuid; receipt: AttachReceipt }): P<Receipt>
  releasePreparation(c: BasketContext, i: Command & { preparationId: Uuid; evidence: ReleaseEvidence }): P<Receipt>
  recordConversion(c: BasketContext, i: Command & { preparationId: Uuid; receipt: ConversionReceipt }): P<ConversionResult>
  reconcileConversion(c: BasketContext, i: Command & { preparationId: Uuid; expectedRevision: Revision }): P<WorkView>

  abandonBasket(c: BasketContext, i: Mutation): P<Receipt>
  closeBasket(c: BasketContext, i: Mutation): P<Receipt>
  restoreBasket(c: BasketContext, i: Mutation & { lineIds?: readonly Uuid[] }): P<BasketView>

  requestExport(c: BasketContext, i: Command & { basketId: Uuid; purpose: Code }): P<Disposition>
  getExport(c: BasketContext, i: { dispositionId: Uuid }): P<{ disposition: Disposition; document?: BasketExport }>
  requestErasure(c: BasketContext, i: Mutation & { policyRef: Id }): P<Disposition>
  restrictDisposition(c: BasketContext, i: Mutation & { action: 'hold' | 'release'; authorityRef: Id; holdRef: Id }): P<Receipt>

  getWork(c: BasketContext, i: { workId: Uuid }): P<WorkView | Disposition>
  getCommandOutcome(c: BasketContext, i: { operation: OperationName; idempotencyKey: string }): P<CommandOutcome>
  listOperationalBaskets(c: BasketContext, i: { status?: BasketStatus; sellerId?: Id; minimumAgeDays?: number
    cursor?: string; limit?: number }): P<Page<OperationalBasket>>
  getReconciliation(c: BasketContext, i: { preparationId: Uuid }): P<Preparation>
  getReportSource(c: BasketContext, i: { from: Instant; to: Instant
    groupBy: readonly ('channel' | 'seller' | 'holderKind' | 'day')[]; cutoff?: Instant }): P<BasketReport>
  getEffectiveSettings(c: BasketContext): P<{ values: Readonly<Record<string, unknown>>; revision: string }>
  getHealth(c: BasketContext): P<Health>

  applySourceNotice(c: BasketContext, i: Command & { source: SourceRef; kind: 'withdrawn' | 'changed' | 'revoked' }): P<Receipt>
  runMaintenance(c: BasketContext, i: { occurrenceId: Uuid; kind: MaintenanceKind; checkpoint?: string }): P<WorkView>
  relayEvents(c: BasketContext, i: { cursor?: string; limit?: number; acknowledge?: readonly Uuid[] }): P<Page<BasketEvent>>

  readonly tasks: readonly { name: `shopping-basket.${MaintenanceKind}`; every: number; run(c: BasketContext): Promise<void> }[]
  readonly eventClaims: { verifyCommitted(eventId: Uuid): Promise<boolean>; checkpoint(eventId: Uuid, receiptRef: Id): Promise<void> }
  readonly privacySource: import('@nuxt-layers/privacy').SourceOwnerPort   // used only when Privacy is composed
  close(): Promise<void>
}
type P<T> = Promise<Result<T>>
export type MaintenanceKind = 'expiry' | 'reconciliation' | 'purge' | 'outbox'
export type OperationName = Exclude<keyof ShoppingBasket, 'tasks' | 'eventClaims' | 'privacySource' | 'close'>
```

`privacySource` implements Privacy's published source-owner port, a type-only import of that optional dependency; a consumer that does not compose Privacy never needs it. It acts for source owner `shopping-basket` with the same authority, holds and receipts as the operations above, over Basket's own records only:

| Method | Basket behaviour |
|---|---|
| `coverage` | Reports the subject's baskets, lines, claim, preparation, conversion, proof and command records; names backups and other owners' data as omissions |
| `request` | Accepts access, portability, erasure and restriction tasks for that subject; refuses other actions; idempotent by task and instruction revision |
| `outcome` | Returns completed, held, partial or unknown per copy kind, never success without evidence |
| `reconcile` | Cancels undispatched work or re-reads the recorded outcome; never repeats an effect |

### Views

```ts
export type BasketStatus = 'active' | 'checkout-in-progress' | 'partially-converted' | 'converted'
  | 'abandoned' | 'expired' | 'closed' | 'restricted' | 'erased'
export type LineState = 'editable' | 'prepared' | 'pending' | 'unknown' | 'accepted' | 'rejected' | 'released'
export type AllowedAction = 'add' | 'edit' | 'remove' | 'refresh' | 'prepare' | 'abandon' | 'close' | 'restore' | 'export' | 'erase'

export type BasketView = {
  basketId: Uuid; channelId: Id; holderKind: 'guest' | 'account'; status: BasketStatus; revision: Revision
  createdAt: Instant; updatedAt: Instant; expiresAt: Instant
  lines: readonly LineView[]                 // ≤100, grouped by seller.id by consumers
  amounts: readonly SellerAmounts[]          // separate per seller and currency
  selectedLineCount: number; allowedActions: readonly AllowedAction[]
  coverage: 'complete' | 'partial' | 'unavailable'
}
export type LineView = {
  lineId: Uuid; version: Revision; seller: SourceRef; product: SourceRef; variant?: SourceRef
  listing?: SourceRef; offer?: SourceRef; options: Selection['options']
  quantity: Decimal; unitCode: Code; selected: boolean; fulfilment?: Fulfilment
  promotionCode?: Code; state: LineState; label?: string
  facts: readonly LineFact[]
}
export type LineFact = {
  lineId: Uuid; kind: 'definition' | 'listing' | 'price' | 'availability' | 'hold'
} & Evidence & { holdExpiresAt?: Instant; availability?: 'available' | 'unavailable' | 'unknown' }
export type AmountPart = { status: 'included' | 'excluded' | 'unknown'; amount?: Decimal }
export type SellerAmounts = {
  seller: SourceRef; currency: string /* ISO 4217 */; kind: 'indicative' | 'firm'; quote?: SourceRef
  coveredLineIds: readonly Uuid[]; subtotal: AmountPart; discounts: AmountPart; tax: AmountPart
  fees: AmountPart; total: AmountPart; observedAt: Instant; validUntil?: Instant
}
export type ProofRotation = { rotationRef: Uuid; replacement: GuestProofSecret; recoveryUntil: Instant }
export type Receipt = { outcome: 'committed' | 'no-change'; refs: readonly { type: Code; id: Uuid }[]
  revision?: Revision; correlationId: Uuid; refusedLineIds?: readonly Uuid[] }
export type Page<T> = { items: readonly T[]; nextCursor?: string; asOf: Instant; coverage: 'complete' | 'partial' }

export type ClaimPreview = {
  previewId: Uuid; guestBasketId: Uuid; accountBasketId?: Uuid; guestRevision: Revision; accountRevision?: Revision
  eligibleLineIds: readonly Uuid[]; refused: readonly { lineId: Uuid; reason: ErrorCode }[]
  conflicts: readonly { conflictId: Uuid; guestLineId: Uuid; accountLineId: Uuid
    kind: 'quantity' | 'variant'; keepSeparateAllowed: boolean }[]
  strategies: readonly ('keep-account' | 'replace' | 'merge')[]; expiresAt: Instant
}
export type ClaimChoice = { conflictId: Uuid } & (
  { choice: 'keep-account' | 'keep-guest' | 'keep-separate' } | { choice: 'quantity'; quantity: Decimal })

export type Preparation = {
  preparationId: Uuid; basketId: Uuid; basketRevision: Revision; correlationId: Uuid
  state: 'prepared' | 'attached' | 'released' | 'settled' | 'unknown'
  createdAt: Instant; expiresAt: Instant; checkout?: CheckoutRef
  lines: readonly (Selection & { lineId: Uuid; lineVersion: Revision; facts: readonly LineFact[]
    disposition: LineState; acceptedQuantity: Decimal })[]
  refused: readonly { lineId: Uuid; reason: ErrorCode }[]
  prerequisites: readonly Code[]
}
export type CheckoutRef = { sessionId: Id; attemptId?: Id }
export type AttachReceipt = {
  preparationId: Uuid; correlationId: Uuid; checkout: CheckoutRef; sourceRevision: string; observedAt: Instant
  lineMapping: readonly { lineId: Uuid; lineVersion: Revision; checkoutLineId: Id }[]
}
export type ReleaseEvidence = { kind: 'no-dispatch' | 'no-attempt'; checkout?: CheckoutRef
  sourceRevision: string; observedAt: Instant }
export type ConversionReceipt = {
  preparationId: Uuid; checkout: CheckoutRef; sourceOwner: 'checkout' | 'order'; sourceResultId: Id
  sourceRevision: string; observedAt: Instant; effectiveAt?: Instant; correctionOf?: Id
  outcomes: readonly { lineId: Uuid; lineVersion: Revision; seller: SourceRef
    outcome: 'accepted' | 'partially-accepted' | 'rejected' | 'cancelled' | 'pending' | 'unknown'
    acceptedQuantity?: Decimal; terminalWithoutCommitment?: boolean; order?: SourceRef; orderLineId?: Id }[]
}
export type ConversionResult = { receipt: Receipt; basketStatus: BasketStatus
  lines: readonly { lineId: Uuid; result: 'applied' | 'duplicate' | 'stale' | 'quarantined' }[] }

export type WorkView = { workId: Uuid; state: 'queued' | 'running' | 'succeeded' | 'failed' | 'cancelled' | 'unknown'
  dueAt?: Instant; checkpoint?: string; disposition?: Code }
export type Disposition = { dispositionId: Uuid; kind: 'expire' | 'erase' | 'export' | 'restrict' | 'restore'
  state: 'requested' | 'completed' | 'held' | 'partial' | 'unknown'; requestedAt: Instant; completedAt?: Instant
  holdRef?: Id; residual?: readonly Code[] }
export type CommandOutcome = { status: 'committed'; receipt: Receipt } | { status: 'unknown' }
export type BasketExport = { schemaVersion: 1; exportedAt: Instant; scope: Scope; cutoff: Instant
  coverage: 'complete' | 'partial'; baskets: readonly BasketView[]
  dispositions: readonly { lineId: Uuid; source: SourceRef; outcome: Code }[] }
export type OperationalBasket = { basketId: Uuid; channelId: Id; status: BasketStatus; holderKind: 'guest' | 'account'
  ageDays: number; lineCount: number; sellerCount: number; unresolvedPreparations: number }
export type BasketReport = { asOf: Instant; sourceCutoff: Instant; coverage: 'complete' | 'partial'
  denominator: 'prepared-seller-groups'
  rows: readonly { group: Readonly<Record<string, string>>; suppressed: boolean
    counts?: Readonly<Record<'created' | 'active' | 'claimed' | 'abandoned' | 'expired' | 'selectedLines'
      | 'removedLines' | 'prepared' | 'accepted' | 'partial' | 'rejected' | 'pending' | 'unknown', number>> }[] }
export type Health = { status: 'ready' | 'degraded' | 'unavailable' | 'unknown'
  features: Readonly<Record<string, 'ready' | 'degraded' | 'unavailable' | 'unknown'>>
  oldestOutboxSeconds?: number; oldestPendingConversionSeconds?: number; expiryBacklog?: number }
```

The export never contains a proof, diagnostic, another subject's data, payment data or a secret. Report windows are ≤366 days; cells below 10 distinct baskets are suppressed where identification is possible, and differencing is prevented.

Listing limits are 1–100, default 50. An `updateLine` that changes nothing it names is `INVALID_REQUEST`.

### Declarations

Basket declares what it owns. An adapter completes each declaration with installation policy (retention, classification, policy references and effective dates) under the receiving provider's contract; it may tighten but never weaken a declared value.

```ts
export type PermissionDeclaration = {
  owner: 'shopping-basket'; name: BasketPermission; description: string
  risk: 'low' | 'medium'; effect: 'view' | 'change'; scopes: readonly ['tenant']
  publicEligible: boolean; guestEligible: false; delegable: boolean; ownerDelegable: boolean
  facts: { channelId?: 'string'; holderKind?: 'string'; sellerId?: 'string' }
  revision: 1; status: 'active'
}
export type SettingDeclaration = {
  key: `shopping-basket.${string}`; owner: 'shopping-basket'; version: 1
  schema: { parse(value: unknown): unknown }; validate(input: { value: unknown }): Promise<boolean>
  default: boolean | number | string; scopes: readonly ('platform' | 'tenant')[]
  visibility: 'server'; sensitivity: 'organisational'; risk: 'low' | 'medium'
}
export type AuditDeclaration = {
  type: AuditFact['type']; version: 1; risk: 'medium' | 'high'
  captureTier: 'standard' | 'controlled' | 'critical'
  allowedOutcomes: readonly AuditFact['outcome'][]; gatesEffect: boolean
}
export type DiagnosticDeclaration = {
  code: BasketDiagnostic['code']; version: 1; severity: BasketDiagnostic['severity']
}
export type ErrorCatalogue = {
  schemaVersion: 1; source: 'shopping-basket'; revision: 1
  definitions: readonly { inputCode: ErrorCode; code: ErrorCode; category: BasketError['category']
    messageKey: BasketError['messageKey']; retry: BasketError['retry']
    severity: 'warning' | 'error' | 'critical' }[]
}
```

- Permissions: names, risk, effect and public and delegation flags are in *Permissions*; `description` is the *Allows* text; `ownerDelegable` equals `delegable`.
- Settings: one per row of *Settings*, with that default and range; all keys accept `platform` and `tenant`. Risk is `medium` for guest, marketplace, inactivity, retention, proof lifetime, external exchange and cache settings, otherwise `low`.
- Audit: `claim`, `privileged-access`, `hold-change`, `policy-override` and `checkout-recovery` are `high` and `critical`; `disposition`, `restore` and `integrity-incident` are `high` and `controlled`; `access-denied` is `medium` and `standard`. All allow every outcome. `gatesEffect` is true for the `critical` types.
- Diagnostics: the codes and severities under *Diagnostics and audit*.
- Errors: the table under *Errors*. Severity is `warning` for invalid, unauthenticated, forbidden, not found, conflict and throttled, `error` for unavailable and internal, and `critical` for `INTEGRITY_FAILED`. Internal codes declare `unknown`; a `BasketError` narrows that to `no` only when no effect is established.

Reports: groups are any of channel, seller, holder kind and UTC day; the source cutoff is at most 900 seconds behind `asOf`, otherwise coverage is `partial`.

### HTTP

The optional adapter mounts once under `/api/shopping-basket/v1` and maps to the operations above with identical authority and validation.

| Operation | Method and path |
|---|---|
| establishGuestProof | `POST /guest-proof` |
| createOrRestoreBasket | `POST /baskets` |
| acknowledgeGuestProof | `POST /guest-proof/acknowledge` |
| listBaskets, getBasket | `GET /baskets`, `GET /baskets/{basketId}` |
| addLine, updateLine | `POST /baskets/{basketId}/lines`, `PATCH /baskets/{basketId}/lines/{lineId}` |
| removeLines, refreshBasket | `POST /baskets/{basketId}/remove-lines`, `POST /baskets/{basketId}/refresh` |
| previewClaim, confirmClaim, cancelClaim | `POST /claims/preview`, `POST /claims/{previewId}/confirm`, `DELETE /claims/{previewId}` |
| prepareCheckout, getPreparation | `POST /baskets/{basketId}/preparations`, `GET /preparations/{preparationId}` |
| attachCheckout, releasePreparation | `POST /preparations/{preparationId}/attach`, `…/release` |
| recordConversion, reconcileConversion | `POST /preparations/{preparationId}/conversion`, `…/reconcile` |
| abandonBasket, closeBasket, restoreBasket | `POST /baskets/{basketId}/abandon`, `…/close`, `…/restore` |
| requestExport, getExport | `POST /baskets/{basketId}/exports`, `GET /exports/{dispositionId}` |
| requestErasure, restrictDisposition | `POST /baskets/{basketId}/erasure`, `…/restriction` |
| getWork, getCommandOutcome | `GET /work/{workId}`, `GET /commands/{idempotencyKey}?operation=` |
| listOperationalBaskets, getReconciliation | `GET /operations/baskets`, `GET /operations/preparations/{preparationId}` |
| getReportSource, getEffectiveSettings, getHealth | `GET /reports`, `GET /settings`, `GET /operations/health` |
| applySourceNotice, runMaintenance, relayEvents | No HTTP route; server ports only |

- Path, query and body carry the operation input without fields already in the path; `Idempotency-Key` carries `idempotencyKey`. Requests are JSON, ≤64 KiB; unknown fields are refused. Responses use `Cache-Control: no-store`.
- Success: 201 for a new basket, 200 for an existing one and for reads and committed commands, 202 for accepted durable work with a queryable reference. Success bodies are the operation's `value`.
- Failure: RFC 9457 problem details with `code`, `retry`, `effect`, `correlationId` and, where permitted, `currentRevision` and `alternatives`. 400 invalid; 401 missing authentication or proof; 403 action denial only when safe to reveal; 404 hidden or missing; 409 revision, replay, state or changed facts; 410 the caller's own expired resource where safe; 429 throttled with `Retry-After`; 503 unavailable or uncertain; 500 internal.
- The guest proof travels only in a `Secure`, `HttpOnly`, `SameSite=Lax` cookie scoped to the API path; it is never in a URL, body echo, log, client storage or server-rendered cache. The adapter sets it from `establishGuestProof` and every rotation, strips `proof` and `replacement` from response bodies (keeping `rotationRef`), and enforces same-origin checks on every mutation. `GET` never changes state.

### Lifecycle and rules

**One current basket.** At most one basket per holder, installation, tenant and channel is in `active`, `checkout-in-progress` or `partially-converted`. Create-or-restore is atomic, including concurrent first use. Another tenant or channel has a separate basket.

| From | Transition |
|---|---|
| active | → checkout-in-progress when lines are prepared; → abandoned (holder); → expired (policy) |
| checkout-in-progress | → active when every attempted line is definitively released or failed; → partially-converted when some is accepted and some intent remains; → converted when all intended lines are accepted and none pending or unknown; → expired (policy), keeping recovery links. Abandon is refused |
| partially-converted | → checkout-in-progress on a new preparation; → converted; → abandoned; → expired |
| converted, abandoned, expired | → closed (`closeBasket`) |
| closed | → erased, or restricted under policy |

A refused transition returns `STATE_CONFLICT`. Activity (create, restore, edit, claim, preparation by the holder) renews inactivity; reads, refreshes, background work, events, reports and bot access do not. Expiry is enforced when an operation runs, even if maintenance is late. A receipt arriving after expiry is recorded without reviving the basket.

**Restore.** An authorised account holder may restore an abandoned, expired or closed basket while its unconverted content is lawfully retained: eligible lines are freshly checked and copied into a new active basket. Unresolved or accepted quantities are not copied. With a current basket already present, restore returns `STATE_CONFLICT` with its ID. A guest whose proof expired or was revoked cannot recover history; a new guest starts empty. Erased data is never recreated.

**Lines.** Quantities are positive exact decimals honouring source units, increments and limits; zero is not removal. Lines with identical seller, product, variant, offer, options, unit and preferences merge only by an explicit `targetLineId`; an equivalent add without one returns `STATE_CONFLICT` with `alternatives`. Different options or fulfilment stay separate. `selected` defaults to `true`; unselected lines serve as save-for-later. Removed lines never reappear through late callbacks. Empty baskets remain usable. Line reference and options are fixed for a line version. No substitution or silent change of variant, quantity or terms occurs. Exceeding a source or basket quantity limit is `INVALID_QUANTITY`; exceeding the line, seller or active-basket limit is `CAPACITY_EXCEEDED`; issuing or using a guest proof where guests are disabled is `ACCESS_DENIED`.

**Facts and amounts.** New references require current Product (and, in a marketplace, listing) evidence; stored intent survives later outages and withdrawals and is flagged. Amounts appear only as Pricing supplies them, per seller and currency; no mixed-currency sum; unknown is not zero. Availability is never a reservation. A change invalidates affected quotes and confirmations. A rejected promotion code is not stored or logged.

**Claim and merge.** Signing in never merges. `previewClaim` needs the guest proof and a freshly authenticated account, in the same installation, tenant, channel and seller scope. With no account basket the guest basket becomes the account's. Otherwise the holder keeps the account basket (guest closed), replaces editable account lines, or merges, choosing explicitly for every quantity or variant conflict; quantities are never summed silently. `confirmClaim` pins both revisions and the preview's policy and expiry, requires acknowledgement of refused lines, then commits the merge, closes the guest basket and revokes the proof in one transaction. Pending or unknown checkout lines, cross-scope transfer or changed revisions refuse (`CLAIM_CONFLICT`). The preview is single use.

**Checkout preparation and conversion.** Only selected, current, eligible lines are prepared; refused lines are reported and do not block other sellers. A preparation pins basket revision, line IDs and versions and source references. A line version has at most one unresolved preparation. The host submits the pinned intent to Checkout and routes back only authenticated, verified receipts; browser callbacks are never truth. `releasePreparation` requires proven absence or no dispatch; expiry alone releases nothing. `recordConversion` validates scope, mappings, monotonic source revision and quantities; conflicting or impossible outcomes are quarantined (`CONVERSION_CONFLICT`) and reconciled. Accepted quantity is subtracted once from exactly the pinned intent; a partial acceptance leaves an editable remainder; rejected or cancelled lines return to editable only on terminal evidence of no commitment. Unknown stays unknown. `acceptedQuantity` is required for `accepted` and `partially-accepted`; a line returns to editable only when `terminalWithoutCommitment` is `true`. The same source result with different content is `CONVERSION_CONFLICT`. An unattached preparation past `expiresAt` must not be submitted, and keeps its lines protected until released on proof. Receipts report each line independently; all other batch writes are all-or-none. Reconciliation never submits an order.

**Disposition.** Past expiry or closure, recoverable unconverted content is kept up to `closedRetentionDays`, then minimised or deleted unless held or unresolved. Export and erasure return scoped receipts that distinguish backup expiry and other owners' duties. After a restore from backup, access stays restricted until dispositions, revoked proofs and checkout outcomes are reconciled.

**Guest proof.** `establishGuestProof` issues a credential and creates nothing; an unbound credential expires after 10 minutes. The first create binds it. A lost create response is recovered only with the same proof and idempotency key. Rotation occurs on qualifying holder activity and trust changes, and always on explicit restore of an existing guest basket; the result carries `proofRotation`, and `acknowledgeGuestProof` retires the predecessor. Until then the predecessor works only for recovery of that exact rotation, at most 2 minutes and never past its expiry; a replay then reissues a fresh replacement and invalidates unacknowledged ones. Claim, revocation, closure, expiry or compromise revoke immediately, with no grace. Only a digest is stored; comparison is constant time through the Cryptographic contract.

### Transactions, concurrency and recovery

- Each mutation atomically checks revision and idempotency and writes state, command receipt and outbox event. There is no cross-owner transaction and no exactly-once transport.
- A stale `expectedRevision` rejects the whole command (`REVISION_CONFLICT`); reload and reapply.
- Idempotency is unique per scope, principal or holder, operation and key. An exact replay returns the recorded result after current authority is rechecked; a different payload returns `REPLAY_CONFLICT`. A revoked caller never receives a cached receipt.
- After `COMMIT_UNCERTAIN` or a lost response, query `getCommandOutcome` with the same key before retrying.
- Cursors are opaque, bound to scope and filter, expire after 15 minutes and order by `updatedAt` descending then ID. Pages hold 50 items by default, 100 at most.
- Cancelling a request before commit has no effect; after commit the effect stands. Cancelling a job stops future work only.
- Maintenance: expiry every 15 minutes, reconciliation of unresolved links every 5 minutes, purge daily, outbox dispatch continuously. Pages of 100, scope-partitioned leases (2 minutes, 60-second slices, 10-second shutdown drain), checkpoint after commit, missed runs catch up. Transient failures retry at 1, 5, 15, 60 minutes then hourly up to 24 hours, then alert and keep; unknown commitments are never discarded. A missing scheduler reports degradation and never extends access.

### Events

Committed changes emit, at least once, `shopping-basket.` + `created`, `line-changed`, `selection-changed`, `claimed`, `prepared`, `checkout-linked`, `conversion-changed`, `abandoned`, `expired`, `closed`, `restored`, `disposition-changed`, `erased`.

```ts
export type BasketEvent = {
  eventId: Uuid; type: `shopping-basket.${string}`; schemaVersion: 1; source: 'shopping-basket'
  scope: Scope; basketId: Uuid; revision: Revision; effectiveAt: Instant; observedAt: Instant
  correlationId: Uuid; causationId?: Uuid; lineId?: Uuid; preparationId?: Uuid; state?: Code
}
```

Events carry no product selection, proof or personal identifier and grant no authority. Consumers deduplicate by `eventId`, tolerate reordering, and re-read the owner on gaps. Consumed withdrawals enter through `applySourceNotice` and receipts through `recordConversion`; late or duplicate notices are ignored or reconciled by source revision. Replay never repeats a commerce effect.

### Errors

Catalogue: Error Normalisation schema 1, source `shopping-basket`, revision 1; `inputCode` equals the code, message key `shopping-basket.error.<CODE>`. Unknown exceptions map to `INTERNAL_FAILURE` without claiming non-commitment; provider messages are never passed through. A failed mapping yields a generic safe failure and never permits retry.

| Code | Category, meaning | Retry |
|---|---|---|
| `INVALID_REQUEST`, `INVALID_REFERENCE`, `INVALID_QUANTITY`, `INVALID_OPTIONS`, `INVALID_SELECTION` | invalid: malformed input, reference, unit or bounds, options, or empty selection | no |
| `UNSUPPORTED_VERSION` | invalid: incompatible contract version | no |
| `AUTHENTICATION_REQUIRED` | unauthenticated: no valid account or proof, or step-up needed | no |
| `ACCESS_DENIED` | forbidden | no |
| `RESOURCE_UNAVAILABLE` | not_found: absent or concealed (indistinguishable) | no |
| `BASKET_EXPIRED`, `STATE_CONFLICT` | conflict: own expired basket, or lifecycle forbids | no |
| `REVISION_CONFLICT`, `CLAIM_CONFLICT` | conflict: stale revision; stale or invalid claim | conditional |
| `REPLAY_CONFLICT` | conflict: same key, different payload | no |
| `SOURCE_CHANGED` | conflict: material terms changed | conditional |
| `SOURCE_WITHDRAWN` | conflict: item no longer offered | no |
| `SOURCE_UNAVAILABLE`, `AUTHORITY_UNAVAILABLE`, `POLICY_UNAVAILABLE`, `TIME_UNAVAILABLE` | unavailable: a mandatory fact, decision or time is missing | conditional |
| `CHECKOUT_UNCERTAIN`, `COMMIT_UNCERTAIN` | unavailable: effect not established | unknown |
| `CONVERSION_CONFLICT` | conflict: inconsistent source receipt, quarantined | unknown |
| `RETENTION_HELD` | conflict: preservation prevents disposal | no |
| `RATE_LIMIT_EXCEEDED`, `CAPACITY_EXCEEDED` | throttled | conditional |
| `INVALID_CONFIGURATION` | invalid: missing or invalid effective settings | no |
| `PERSISTENCE_UNAVAILABLE`, `AUDIT_UNAVAILABLE` | unavailable: required service | conditional |
| `INTEGRITY_FAILED`, `INTERNAL_FAILURE` | internal | unknown if the effect is unknown, otherwise no |

### Diagnostics and audit

Diagnostics are `BasketDiagnostic` values. Codes (prefix `shopping-basket.`): `validation-rejected` (warn), `revision-conflict`, `ready`, `recovered` (info); `source-unavailable`, `policy-unavailable`, `rate-limited`, `work-delayed` (warn); `persistence-failed`, `commit-uncertain`, `conversion-conflict`, `outbox-failed`, `audit-unavailable` (error); `isolation-violation` (fatal). No payload, shopping list, proof or personal identifier. A failing sink never recurses or undoes a commit. Claim, privileged disclosure, hold or erasure override and sensitive recovery require an `accepted` or `duplicate` audit receipt before disclosure or irreversible action.

## Permissions

Registered with Authorisation as owner `shopping-basket` through the exported `permissionDefinitions`. A guest is a public caller: only permissions marked public apply, the decision names the exact basket or channel, and Basket additionally verifies the proof on every guest operation. Delegation applies only to the exact basket and never gives seller access or unrestricted impersonation.

| Permission | Allows | Risk / effect | Public | Delegable | Extra rule |
|---|---|---|---|---|---|
| `shopping-basket.guest:establish` | Issue a proof in a guest-enabled channel | low / change | Yes | No | Rate limited; no basket access |
| `shopping-basket:read` | Read own basket and preparations | low / view | Yes | Yes | |
| `shopping-basket:edit` | Create, change, abandon, close, restore | low / change | Yes | Yes | |
| `shopping-basket:prepare` | Prepare checkout | medium / change | Yes | Yes | |
| `shopping-basket:claim` | Claim or merge | medium / change | No | No | Account freshly authenticated, plus proof; both resources decided |
| `shopping-basket.conversion:record` | Attach, release, record receipts | medium / change | No | No | Checkout or Order qualified workload, its preparation only |
| `shopping-basket:reconcile` | Reconciliation views and work | medium / change | No | No | Approved operator or task, exact scope |
| `shopping-basket.privacy:export` | Export | medium / view | Yes | No | Account reauthentication; guest proof plus current risk check |
| `shopping-basket.privacy:erase` | Erasure | medium / change | Yes | No | As above |
| `shopping-basket.privacy:manage` | Holds and restrictions | medium / change | No | No | Rights workload or officer with evidence; human override needs recent phishing-resistant step-up |
| `shopping-basket:operate` | Minimised operational list and health | medium / view | No | No | No line selections |
| `shopping-basket:report` | Aggregates | low / view | No | No | Permitted scope only |
| `shopping-basket.settings:read` | Effective settings | low / view | No | No | |
| `shopping-basket:maintain` | Maintenance, source notices | medium / change | No | No | Dedicated workload |
| `shopping-basket:relay` | Drain events | medium / view | No | No | Dedicated workload |

`guestEligible` (Authentication guest sessions) is false for all. Recency and assurance are judged by the access decision; Basket answers `step-up` with `AUTHENTICATION_REQUIRED`. Every operation makes a live decision; decisions are not cached, and revocation or tenant suspension denies subsequent access and cancels undispatched delegated work. `getCommandOutcome` requires the original operation's permission; `getWork` requires `read` or `operate`.

## Screens

Optional; `presentation: false` removes every route and leaves all other behaviour. Paths are configurable. Screens use only the operations above, Theme Manager semantic tokens and UI components.

| Screen (default path) | Content and actions |
|---|---|
| Basket `/shopping-basket` | Seller sections, items, options, quantity, selection, amounts with unknowns, preference, expiry; add, edit, select, remove, confirmed bulk clear, refresh, prepare |
| Claim `/shopping-basket/claim` | Both baskets, conflict choices, refused lines, strategy, confirm, cancel, restart on stale preview |
| Recovery `/shopping-basket/recovery` | Per seller and line status, refresh, remaining lines, restore; never a blind retry |
| Privacy `/shopping-basket/privacy` | Retention, export, erasure, held, partial and unknown receipts with confirmation |
| Operations `/admin/shopping-basket` | Scoped counts, lag, filters, minimised list |
| Reconciliation `/admin/shopping-basket/reconciliation` | Attempt references, safe disposition, lookup progress |
| Settings `/admin/shopping-basket/settings` | Effective policy and revision; edits go through Configuration |

A customer indicator shows only the selected line count from an authorised view. Message namespace `shopping-basket` in root `i18n/`: `screen.<id>.*`, `action.<operation>`, `field.<field>`, `state.<state>`, `fact.<status>`, `validation.<rule>`, `feedback.<outcome>`, `error.<CODE>`, `help.<context>`, `a11y.<control>`; en-GB supplied, fallback exact → language → en-GB, host overrides after defaults, CLDR/Intl formatting and text direction. Parameters are bounded counts, quantities, Money, instants, durations and safe source labels only. Help in root `help/`: contexts `shopping-basket.` + `basket`, `selection`, `amounts`, `claim`, `checkout`, `recovery`, `privacy`, `operations`, `reconciliation`, `settings`; operator content is not public. Hidden navigation never grants authority.

## Headless surface

Any screen, host-built or shipped, must: render loading, empty, saving, success, denied, stale, validation, unavailable or offline, and unknown states; never show an optimistic acceptance; preserve unsaved input on conflict and offer explicit reload and reapply; show unknown amounts as unknown, and price provenance and extra charges without preselected paid extras; keep each seller's result separate; never auto-retry an uncertain checkout; require explicit claim choices; clear cached basket views on sign-out or scope change; store no proof or basket in client storage; acknowledge rotations; announce status accessibly and meet WCAG 2.2 AA, including keyboard, screen reader, zoom, small screens, reduced motion and no colour-only status.

## You will hit this

- A basket is personal. A group, organisation or seller never gains one by membership, and no basket is shared or collaborative.
- Guests are `public` callers. A guest proof is not a session, account or IAM standing.
- Every command needs an idempotency key, except proof issue and acknowledgement (keyed by the proof and rotation) and maintenance (keyed by occurrence); every change to an existing basket also needs its `expectedRevision`.
- Signing out clears account data and never turns it into a guest basket.
- Claim, export and erasure need fresh account authentication; privacy overrides need phishing-resistant step-up.
- A price or availability may be unknown; do not treat it as zero or in stock.
- `prepareCheckout` does not create a checkout or order. The host submits the intent and returns receipts.
- A lost checkout response means look up first, never create a second attempt.
- Product, Audit, Privacy and Legal decisions are mandatory: with them missing the affected operation fails closed.
- Capacity is 100 lines, 10 sellers, 100 IDs per batch and 64 KiB per request.

## Identifiers and UUIDs

Basket allocates its IDs with UUID Generator contract 1 (`@nuxt-layers/uuid-generator`), `generateUuid()` (version 7, the provider default). It accepts only a successful result with the requested version, RFC variant, canonical lowercase text and matching 16 bytes. A failure or invalid output refuses the affected allocation (`INTERNAL_FAILURE`, no effect); no identifier is fabricated. A confirmed collision is retried within a bounded policy and never overwrites; a replay or import preserves allocated identifiers. UUIDs are not secrets and never serve as guest proofs, which come from the runtime's cryptographically secure random source.

## Security, privacy and performance

Tenant and holder scope are enforced in every query, with no cross-tenant merge, federation, shared link or platform-wide view. Separate runtime and migration database roles; parameterised queries; input allowlists; quotas; no enumeration. No card data, addresses, full profiles or raw provider messages are stored. Data is protected in transit and at rest; retention, restriction and erasure come before commercial convenience. Market and jurisdiction are supplied by the host and Legal Compliance; this contract asserts no legal compliance. The implementation maintains `STORAGE-REGISTER.md` for cookies, caches, backups and connectors.

Reference targets (application and database each 2 vCPU, 4 GiB; 100,000 baskets, 1,000,000 lines, 10 tenants, 100 concurrent holders): 50 reads and 20 writes per second for 15 minutes, p95 local read ≤250 ms and mutation ≤500 ms, p99 ≤2 s; remote refresh or preparation ≤5 s with per-source uncertainty; 5,000 queued events recovered within 10 minutes; RPO ≤15 minutes and RTO ≤4 hours subject to verified host backup. Saturation throttles; committed state is never lost. These are acceptance targets, not claims.

## Compatibility

Operations, HTTP shapes, events, settings and error codes are versioned with compatibility version `1`. Additive fields and codes are compatible: consumers ignore unknown response fields and treat an unknown code as an internal failure without retry. A removal or change of meaning needs a new major version, coordinated dual readers and a deprecation notice. Migrations preserve identifiers, revisions, pending work, revocations and replay receipts, and refuse incompatible writers. Optional external exchange uses these same operations with explicit consent and provenance; native export is the portable format, and import is ordinary validated adds.

## Test doubles and verification

```ts
export function createShoppingBasketDouble(options: {
  clock: { now(): string; advance(milliseconds: number): void }
  channels: readonly Channel[]; settings?: Partial<Record<string, unknown>>
  access?: AccessPort; policy?: PolicyPort; audit?: AuditPort
  product?: ProductPort; marketplace?: MarketplacePort; pricing?: PricingPort
  inventory?: AvailabilityPort; booking?: AvailabilityPort; checkout?: CheckoutLookupPort
  loseResponseFor?: readonly OperationName[]   // commit, then fail with COMMIT_UNCERTAIN
}): ShoppingBasket
```

Omitted sources are absent, and omitted access, policy and audit refuse. `createShoppingBasketDouble` from `…/testing` implements `ShoppingBasket` in memory with the same types, validation, errors, permissions, lifecycle, idempotency, isolation and events. It takes a controllable clock and scripted port answers, including denial, outage, withdrawal, changed price, unknown and lost-response-after-commit. It refuses to start outside test configuration, keeps proofs in memory only as digests, and is never evidence of real-provider behaviour. Consumers must not write permissive stubs that accept what this contract refuses.

Acceptance, by gate: G3 uses this document alone with real providers and an independent non-Nuxt consumer; G4 verifies the composed host and real source journeys. Required outcomes: persistence across restart and devices, and one current basket under concurrency; lost create and rotation recovery without key-only access; exact quantities and limits; source withdrawal and outage without loss or false price; claim and merge including stale and concurrent cases; selective multi-seller preparation, partial, duplicate, out-of-order and conflicting receipts with no duplicate commitment; expiry and restore rules; revision, replay, atomic outbox, migration and database role isolation; tenant, channel, seller, account, guest and delegate isolation with indistinguishable missing and foreign IDs; export, aggregate suppression and evidence gates; workload targets and outage recovery; absent optional providers; composition within 50 lines; full screen journeys and accessibility.

## Open reconciliation

These depend on other owners; Basket's behaviour above does not change while they are open. An adapter that cannot be built refuses the affected operation.

| Item | Owner | Needed |
|---|---|---|
| Checkout lookup by preparation and correlation | Checkout | A published lookup matching `CheckoutLookupPort`; until then receipts are delivered by the consumer |
| Intent submission and receipts | Checkout, Order | Published session, attempt and seller or line result shapes mapped to `AttachReceipt` and `ConversionReceipt` |
| Listing and quote interfaces | Marketplace, Pricing | Pricing v1 target binding below; other source facets separately qualified |
| Selection validation adapter | Host | Product publishes `validateSelection` (compatibility 1). Map `usable` and `reasons` to `status`, `pinned.revisionId` to `sourceRevision`, and `configurationKey`, `increment` and `maximum` from `pinned` and `descriptor`; Product states no availability |
| Stock keyed by product and variant | Inventory | Its published availability takes stock profiles; a host or Inventory mapping is needed |
| Capacity observation by selection | Booking | Mapping of offering and interval to a selection |
| Rights, hold and retention decisions | Privacy, Legal Compliance | Binding of `PolicyPort` to their published decisions |
| Logging intake | Logging | Binding of `DiagnosticPort` to the accepted producer operation |
| Report source binding | Reporting | An importable report-source definition, which Basket then implements over `getReportSource` as a compatible addition |


## Pricing compatibility v1 — additive target binding

The authoritative source is Pricing's root CONTRACT.md (target v1); use only its public types and typed service. This section coordinates the approved owner boundary; it is not a release, implementation or change to legacy public shapes. Reference resolution, scope, purpose, actor, deadline and permission are independently qualified before every call; no browser-supplied authority. No consumer price calculation, storage access, synchronous reverse dependency or speculative fallback. Unknown effect reconciles by the original operation identity and stable key; new keys must not be used to hide uncertainty.


The owner-bound adapter implements existing PricingPort using Pricing's CommercialPricingFacetV1, not a new browser route. Resolve seller and source offer (offer, else variant/product only if independently qualified) using source owner facts; preserve lineKey as lineId, exact unitCode/quantity, subjectId as qualified buyer or opaque consumer reference and promotionCode as one code. Partition by seller and currency, refuse ambiguous currency/offer; never combine sellers. A display calculation uses calculatePrice; an actual quote uses issueQuote with quote kind and a stable key derived from basket ID/revision, exact seller group and attempt, retained by Basket. The adapter must not create a firm hold for an ordinary preview or retain ownership of Pricing budget. For a firm result require complete priced lines, current expiry, verified quote and hold references when needed. Project only the exact Pricing-issued commercial projection: coveredLineIds from line IDs, subtotal/discounts/tax/fees/total each as AmountPart with unknown represented explicitly, kind, seller, currency, quote reference and observedAt/validUntil. No consumer rounding, inferred zero, mixed currencies, or re-summing as an independent source. If the full projection cannot be represented, return a qualified unknown/unavailable amount for that group and block preparation where required. The source port never accepts commercial commitment, reserves stock or redeems a promotion. Preserve existing PricingPort and mocked calls; production adapters must bind the canonical service and no pinned prior quote is silently substituted.
