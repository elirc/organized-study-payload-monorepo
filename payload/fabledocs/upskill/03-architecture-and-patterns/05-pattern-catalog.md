# Pattern Catalog

Sixteen patterns, each verified in this repo. Goal: **recognition** — see the shape in any codebase and name what it buys, what it costs.

---

## Pattern 1: Authorization as query constraint (row-level security in the app layer)

Problem it solves: per-row permissions without fetching-then-filtering (which breaks pagination and leaks counts).
General shape: access check returns `true | false | QueryFragment`; fragment is AND-ed into every read.
Real example: [executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42) → [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22) → [find.ts#L154](../../../packages/payload/src/collections/operations/find.ts#L154)
Second example: version reads combine the same way in [findVersions.ts](../../../packages/payload/src/collections/operations/findVersions.ts).
Why this implementation works: one AND at one choke point; impossible to paginate wrong.
Failure modes: access functions with side effects or slow queries run on *every* request; `overrideAccess: true` skips it all; complex fragments can defeat indexes.
Use it when: multi-user reads over shared tables. Avoid when: rules need data the query language can't express (then post-filter a *bounded* set, or push to DB RLS).
Interview angle: "design multi-tenancy" — this is the app-layer answer; DB-level RLS is the stronger/less portable sibling.
Drill: write the fragment for "editors see drafts, others only published".

## Pattern 2: Request-scoped transaction context

Problem it solves: atomic multi-write use cases without threading a `tx` argument through 50 functions.
General shape: transaction handle rides the request context; helpers begin/commit exactly once via an ownership flag.
Real example: [initTransaction.ts#L9-L35](../../../packages/payload/src/utilities/initTransaction.ts#L9-L35); ownership at [create.ts#L73](../../../packages/payload/src/collections/operations/create.ts#L73)
Second example: [login.ts#L249-L250](../../../packages/payload/src/auth/operations/login.ts#L249-L250) — tx begun only after password check (attempt counters must persist on failure).
Why it works: `req` already flows everywhere; the Promise-typed ID handles racing initializers (L13-17).
Failure modes: forget to pass `req` → silent non-atomicity; long tx windows holding connections; nested commit by non-owner.
Use it when: request-shaped work. Avoid when: background/batch contexts where "the request" doesn't exist — make context explicit there.
Interview angle: "how do you keep a service-layer write atomic?" — context-propagation vs explicit-tx-parameter tradeoff.
Drill: find one hook in [test/hooks](../../../test/hooks) that passes `req` and one nested op anywhere that doesn't (search `payload.update(` without `req`).

## Pattern 3: Deferred promise bridge (callback API → imperative lifecycle)

Problem it solves: a library only offers `transaction(callback)`; you need begin/commit/rollback across modules.
General shape: enter the callback, capture its resources, park it on a promise; store resolve/reject externally; call them later.
Real example: [drizzle/src/transactions/beginTransaction.ts#L27-L64](../../../packages/drizzle/src/transactions/beginTransaction.ts#L27-L64)
Second example: the connect-failure guard in the same file (L48-58) — a second deferred so failures can't hang waiters.
Why it works: promises are one-shot and thread-safe-ish in JS's single thread; the sessions map gives an addressable handle (UUID).
Failure modes: leaked sessions if commit/rollback never called; zombie transactions on process crash; double-resolve bugs.
Use it when: bridging callback-scoped resources into your own lifecycle. Avoid when: you can just pass the `tx` through — simpler wins.
Interview angle: classic "implement a Deferred" warm-up, with a production justification story.
Drill: reimplement from memory in 20 lines; handle "connection fails before callback runs".

## Pattern 4: Ports & adapters (the `payload.db` contract)

Problem it solves: support five databases without five codebases.
General shape: core defines an interface; adapters implement; capabilities are optional and feature-detected.
Real example: contract [database/types.ts](../../../packages/payload/src/database/types.ts); feature detection [initTransaction.ts#L23-L34](../../../packages/payload/src/utilities/initTransaction.ts#L23-L34)
Second example: email adapters ([packages/email-nodemailer](../../../packages/email-nodemailer), [email-resend](../../../packages/email-resend)); storage adapters.
Why it works: operations never see SQL/Mongo; test matrix (`test:int:postgres|sqlite`) enforces the contract behaviorally.
Failure modes: contract widens until adapters can't keep up; lowest-common-denominator features; silent capability degradation (no-tx Mongo).
Use it when: genuinely multiple implementations exist/planned. Avoid when: one DB forever — the indirection is pure tax.
Interview angle: "how would you support Postgres and Mongo?" — and the honest cost answer.
Drill: count methods on the contract; pick two an adapter could plausibly skip and find what breaks.

## Pattern 5: One operation, many transports

Problem it solves: REST, GraphQL, and in-process callers drifting in behavior/security.
General shape: transports parse & delegate; use-case logic lives once.
Real example: REST catch-all [rest/index.ts#L8-L61](../../../packages/next/src/routes/rest/index.ts#L8-L61) and GraphQL resolvers ([packages/graphql/src](../../../packages/graphql/src)) both call [createOperation](../../../packages/payload/src/collections/operations/create.ts#L64) etc.
Second example: Local API wrappers [collections/operations/local](../../../packages/payload/src/collections/operations/local).
Why it works: authz/hooks/versioning literally cannot diverge per protocol.
Failure modes: transport-specific needs (GraphQL joins disabled at [find.ts#L189](../../../packages/payload/src/collections/operations/find.ts#L189)) leak flags into operations; the flag soup grows.
Use it when: >1 transport, always. Avoid when: never — this one's near-universal.
Interview angle: "where do you put business logic?" — the service/use-case layer answer with receipts.
Drill: list the `req.payloadAPI` checks inside operations (grep) — each is a controlled leak; judge each.

## Pattern 6: Hook pipeline with data folding

Problem it solves: extensibility at lifecycle points without subclassing.
General shape: ordered async reducers: `data = (await hook(args)) || data`.
Real example: [create.ts#L197-L227](../../../packages/payload/src/collections/operations/create.ts#L197-L227) (beforeValidate/beforeChange collection hooks)
Second example: field-level hooks inside walkers ([fields/hooks](../../../packages/payload/src/fields/hooks)).
Why it works: sequential await = deterministic order; `|| data` makes return optional.
Failure modes: `|| data` swallows intentional falsy returns; hooks are arbitrary code inside your transaction (latency, failures, privilege); order dependencies are implicit.
Use it when: user-extensible lifecycle. Avoid when: internal-only logic — call functions directly, keep the pipeline for the public seam.
Interview angle: middleware/plugin design; compare Express middleware, Django signals, Payload hooks.
Drill: what happens if a beforeChange hook throws? Trace to `killTransaction` in the operation's catch.

## Pattern 7: Config compilation (sanitize + inject)

Problem it solves: a friendly user config vs a complete runtime config.
General shape: defaults deep-merged, derived structures computed, **system features injected as ordinary config** at boot.
Real example: [config/sanitize.ts#L350-L428](../../../packages/payload/src/config/sanitize.ts#L350-L428) — jobs collection, locked-documents, preferences pushed into `config.collections`.
Second example: defaults merge for jobs access [config/defaults.ts#L135-L143](../../../packages/payload/src/config/defaults.ts#L135-L143).
Why it works: system features get CRUD/admin/access/migrations for free by *being* collections.
Failure modes: sanitize-order coupling (comment at L368: jobs before locked-documents); user overrides colliding with injected slugs; "where did this collection come from?" confusion.
Use it when: config-driven systems. Avoid when: config is small — compile step obscures more than it buys.
Interview angle: "how do frameworks turn config into behavior?" — sanitize/compile/validate at boot, fail fast.
Drill: find every `config.collections.push` in sanitize.ts and name each injected collection's purpose.

## Pattern 8: Batching dataloader (N+1 defense)

Problem it solves: populating relationships turning 1 query into N.
General shape: collect keys during a tick, flush one `IN` query, distribute results.
Real example: [dataloader.ts#L13-L133](../../../packages/payload/src/collections/dataloader.ts#L13-L133) — batch key = full find-args tuple incl. `transactionID`.
Second example: GraphQL resolvers get it implicitly (the loader lives on `req`).
Why it works: batching key includes locale/depth/access flags so results can't cross-contaminate.
Failure modes: sequential flush per batch-combination (deliberate, L91-93); caching within a request only — stale within long requests is possible if you mutate then re-read via loader (*investigate* cache invalidation on write).
Use it when: any populate/join layer above a DB. Avoid when: the DB does the join better (SQL joins) — note the joins feature bypasses this path.
Interview angle: the N+1 question, answered with a production loader's batch-key design.
Drill: why is `transactionID` in the batch key? What breaks without it?

## Pattern 9: Discriminated-union AST + walkers (interpreter)

Problem it solves: one field schema driving DB, validation, UI, GraphQL, types.
General shape: data-as-config (union nodes), multiple interpreters traverse.
Real example: `Field` union ([fields/config/types.ts](../../../packages/payload/src/fields/config/types.ts)); walkers [fields/hooks/beforeChange](../../../packages/payload/src/fields/hooks/beforeChange), afterRead, [drizzle schema builder](../../../packages/drizzle/src/schema).
Second example: form-state builder is another interpreter ([fieldSchemasToFormState](../../../packages/ui/src/forms/fieldSchemasToFormState)).
Why it works: adding an interpreter never touches the schema; TS narrows per node type.
Failure modes: adding a *node type* touches every interpreter (expression problem); traversal bugs (nested arrays/blocks/tabs) are the repo's hardest bug class — see the sheer size of [test/fields](../../../test/fields).
Use it when: one schema, many consumers. Avoid when: two consumers, simple data — just write functions.
Interview angle: "how would you build a form builder / schema-driven UI?"
Drill: follow one `array` field through: types → drizzle table → beforeChange walker → form state.

## Pattern 10: Strategy pattern for authentication

Problem it solves: multiple ways to establish identity (cookie JWT, API key, SSO plugin).
General shape: ordered strategy list; first non-null user wins.
Real example: [executeAuthStrategies.ts](../../../packages/payload/src/auth/executeAuthStrategies.ts); strategies in [auth/strategies](../../../packages/payload/src/auth/strategies)
Second example: custom strategies via config (`auth.strategies`), tested in [test/auth](../../../test/auth).
Why it works: `req.user` production is uniform; downstream code never cares which strategy fired (`user._strategy` records it).
Failure modes: order matters; a permissive strategy early masks stricter ones; each strategy is a full authn bypass if buggy.
Use it when: >1 identity source. Avoid when: one source — a function is fine.
Interview angle: "add SSO to an existing app without rewriting auth".
Drill: write a header-based strategy for tests (see `relyOnRequestHeadersSlug` usage in [test/access-control](../../../test/access-control)).

## Pattern 11: Queue-as-collection (DB-backed jobs)

Problem it solves: background work without new infrastructure.
General shape: jobs are rows; workers poll/claim; an HTTP trigger fits serverless cron.
Real example: collection injected at [sanitize.ts#L391-L405](../../../packages/payload/src/config/sanitize.ts#L391-L405); trigger [run.ts#L11-L110](../../../packages/payload/src/queues/endpoints/run.ts#L11-L110); runner [runJobs](../../../packages/payload/src/queues/operations/runJobs/index.ts)
Second example: schedule stats as an injected *global* ([sanitize.ts#L376-L389](../../../packages/payload/src/config/sanitize.ts#L376-L389)).
Why it works: reuses transactions, admin UI, access control; zero extra services.
Failure modes: polling latency; DB contention at scale; claiming semantics under concurrent runners (*investigate before asserting*); serverless needs an external clock.
Use it when: modest volume, ops simplicity valued. Avoid when: high throughput/low latency — graduate to SQS/BullMQ/Temporal.
Interview angle: "build a job queue on Postgres" — SKIP LOCKED discussion; then when to stop.
Drill: design the claim query you'd want (status flip + timestamp) and check what runJobs actually does.

## Pattern 12: Append log + in-place autosave (versions)

Problem it solves: full history without exploding storage on every keystroke.
General shape: real saves append snapshot rows; autosaves mutate the latest autosave row; retention caps the log.
Real example: [saveVersion.ts#L73-L111](../../../packages/payload/src/versions/saveVersion.ts#L73-L111) (`shouldUpdate` when autosave), retention L140-151
Second example: draft reads query the log as if it were the table ([find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201)).
Why it works: snapshot (not diff) rows make restore trivial; autosave-in-place bounds write amplification.
Failure modes: parent/version divergence if any path writes one without the other; retention deleting a version someone links to; snapshot tables bloat.
Use it when: humans edit documents. Avoid when: high-frequency machine writes — use event sourcing or CDC instead.
Interview angle: "design undo/version history" — snapshots vs diffs vs events, argued with costs.
Drill: find how *restore* works ([restoreVersion.ts](../../../packages/payload/src/collections/operations/restoreVersion.ts)) — is it a new version? (Check `operation === 'restoreVersion'` at [saveVersion.ts#L92](../../../packages/payload/src/versions/saveVersion.ts#L92).)

## Pattern 13: Server-authoritative form state

Problem it solves: validation/conditions/permissions logic duplicated client-side drifts and leaks rules.
General shape: client holds dumb value state; server computes field state; merge protects in-flight edits.
Real example: [buildFormState.ts#L60-L219](../../../packages/ui/src/utilities/buildFormState.ts#L60-L219); merge [mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts)
Second example: table/list state built the same way ([buildTableState.ts](../../../packages/ui/src/utilities/buildTableState.ts)).
Why it works: config functions can't serialize; so the *evaluation* travels to the config, not vice versa.
Failure modes: chattiness (debounce required); race between round-trips; server function must re-auth (L67) or it's a data leak.
Use it when: rules live server-side and change often. Avoid when: offline-first or latency-critical forms.
Interview angle: "client vs server validation" with an unusual, defensible architecture to cite.
Drill: what does `checkForStaleData` (L93) enable? Connect to locked-documents.

## Pattern 14: Name resolution across a serialization boundary (import map)

Problem it solves: config references React components; RSC can't serialize functions to the client.
General shape: pass a *string name* across the boundary; both sides share a generated name→module registry.
Real example: import map generation [test/generateImportMap.ts](../../../test/generateImportMap.ts); consumed via `req.payload.importMap` ([buildFormState.ts#L144](../../../packages/ui/src/utilities/buildFormState.ts#L144))
Second example: db adapters referenced by package name in configs/templates.
Why it works: codegen keeps registry and reality in sync; stale map = loud build-time-ish failure.
Failure modes: forgetting to regenerate; dynamic names defeat static analysis.
Use it when: functions/components must cross RPC/RSC boundaries. Avoid when: values are data — just serialize them.
Interview angle: "how do RSC frameworks reference client components?" — same mechanism as React's own module references.
Drill: break it on purpose in dev (reference a bogus component path) and observe the failure mode.

## Pattern 15: Egress guard at the socket layer (safeFetch)

Problem it solves: SSRF via user-supplied URLs.
General shape: validate the *resolved IP* at DNS-lookup time inside the HTTP agent; kill redirects; treat URL strings as untrusted forever.
Real example: [safeFetch.ts#L35-L59](../../../packages/payload/src/uploads/safeFetch.ts#L35-L59) (lookup interceptor), L88 `redirect: 'manual'`, L76-84 raw-IP handling
Second example: "No second example found" — it's the single egress choke point for uploads; *verify other user-URL fetches route through it* (good audit ticket).
Why it works: string-level blocklists lose to redirects/DNS tricks; socket-level checks can't be bypassed by representation games.
Failure modes: IPv6/odd encodings (handled: bracket stripping); DNS answers changing between check and connect are mooted because the check *is* the connect's lookup.
Use it when: any server-side fetch of user-controlled URLs. Avoid when: outbound is to a fixed allowlist — then just allowlist.
Interview angle: the SSRF question, answered a level deeper than "validate the URL".
Drill: the three-bypass drill in [Flow 6](../01-codebase-cartography/05-key-flows.md#flow-6-file-upload-with-external-fetch--ssrf-boundary).

## Pattern 16: Method override for URL-length limits

Problem it solves: GET semantics (caching, no body) with query strings too long for URLs (huge `where` clauses).
General shape: POST + `X-HTTP-Method-Override: GET`; server rewrites into an internal GET.
Real example: [handleEndpoints.ts#L81-L132](../../../packages/payload/src/utilities/handleEndpoints.ts#L81-L132), used by the relationship UI (comment L83-84)
Second example: GraphQL sidesteps it entirely (queries in POST bodies by design).
Why it works: contained rewrite at the router; downstream code sees a normal GET.
Failure modes: cache/CDN layers won't cache it; **and read L96-L107 slowly** — `fallbackLocale=${data.depth}` (copies the wrong field) and an `&` appended without a `?` when only `fallbackLocale` is present. *Confirmed by reading, unverified at runtime* — see [risk register](../09-reference/risk-register.md) R1.
Use it when: forced by URL limits. Avoid when: you control the client — prefer POST-with-body semantics officially.
Interview angle: "REST purity vs pragmatism" — a real example beats theory.
Drill: write the failing test description for the L106 issue (inputs: JSON body with `fallbackLocale` set, no `locale`).
