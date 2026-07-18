# JS / TS / Node Deep-Dive — 14 Question Cards

Format per card: what it tests · repo anchor · junior/mid/senior answer contrast · follow-ups · drill. Answer aloud in 90 seconds before reading the contrast.

---

## Q1: "Walk me through what happens when an async function awaits."
Round: JS deep-dive. Testing: event-loop model beyond buzzwords.
Repo anchor: [initTransaction.ts#L13-L32](../../../packages/payload/src/utilities/initTransaction.ts#L13-L32).
Junior: "it pauses until the promise resolves."
Mid adds: the function returns to the caller immediately; the continuation is queued as a microtask; *anything* can interleave between the lines — including another request touching shared state.
Senior includes: a concrete race and its guard — Payload assigns a Promise to `req.transactionID` *synchronously before awaiting*, so a second caller sees "in progress" instead of racing to create a second transaction.
Follow-ups: microtask vs macrotask ordering; what if two awaits mutate the same object?
Drill: narrate the two-concurrent-callers timeline from the anchor.

## Q2: "When would you NOT use Promise.all?"
Testing: serial-vs-parallel judgment. Anchor: [dataloader.ts#L91-L133](../../../packages/payload/src/collections/dataloader.ts#L91-L133).
Junior: "when you need results in order" (wrong — all preserves order).
Mid: when operations share a resource that can't multiplex — Payload runs batched queries sequentially because they share one DB transaction session.
Senior: adds failure semantics (all rejects fast, allSettled for independent effects) and backpressure (unbounded parallel fan-out vs a pool).
Follow-ups: how would you parallelize *safely* here? (Only batches without a shared transactionID.)

## Q3: "What's a closure, and where do they bite in production?"
Testing: fundamentals via war story. Anchor: the lifted resolve/reject in [beginTransaction.ts#L27-L64](../../../packages/drizzle/src/transactions/beginTransaction.ts#L27-L64) (closure as the *feature*), stale-closure risk in [Form/index.tsx#L248](../../../packages/ui/src/forms/Form/index.tsx#L248) (closure as the *bug*).
Junior: definition.
Mid: the deferred pattern — closures over `resolve`/`reject` let commit/rollback live outside the callback that created them.
Senior: contrasts feature vs footgun: React callbacks capturing stale state, fixed by dependency arrays/refs; names capture-by-reference semantics.

## Q4: "How do you handle errors in a large Node service?"
Testing: error architecture. Anchor: typed errors ([errors/index.ts](../../../packages/payload/src/errors)), single HTTP mapping ([routeError.ts](../../../packages/payload/src/utilities/routeError.ts)), centralized rollback ([killTransaction](../../../packages/payload/src/utilities/killTransaction.ts)).
Junior: try/catch everywhere.
Mid: throw typed errors deep, translate at the boundary once; rollback in the operation's catch, not per-callsite.
Senior: the *meaning-changing catch* hazard — [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132) converts every verify failure (incl. DB down) into "anonymous"; fine for auth defaults, disastrous if copied blindly. Preserve failure classes even when collapsing results.

## Q5: "Design a function that begins a DB transaction usable across many modules."
Testing: async API design. Anchor: [initTransaction.ts](../../../packages/payload/src/utilities/initTransaction.ts) + context-carrying `req`.
Junior: return the tx and pass it everywhere.
Mid: attach to a request context; ownership flag so only the initiator commits.
Senior: the Promise-typed-ID trick for racing initializers; what breaks in background contexts with no request; AsyncLocalStorage as the alternative with its own tradeoffs.

## Q6: "Bridge this callback-only API to begin/commit/rollback." (live-coding favorite)
Testing: promise mechanics under fingers. Anchor: [beginTransaction.ts#L27-L64](../../../packages/drizzle/src/transactions/beginTransaction.ts#L27-L64).
Junior: struggles to invert control.
Mid: writes the deferred (park the callback on a promise, lift resolve/reject out).
Senior: handles the "connection fails before callback runs" branch (L48-58) unprompted — mention it even if you don't code it.
Drill: write it in 15 minutes cold; compare against the file.

## Q7: "What does `data = (await hook(args)) || data` do, and what's wrong with it?"
Testing: careful reading + API-design taste. Anchor: [create.ts#L197-L209](../../../packages/payload/src/collections/operations/create.ts#L197-L209).
Junior: "runs hooks."
Mid: sequential async reducer; returning undefined keeps previous data.
Senior: `||` swallows *legitimate falsy* returns; `??` differs (null/undefined only); the contract "return nothing = no change" is convenient but unrepresentable states would be safer (e.g. explicit `{ data }` wrapper).

## Q8: "How do you keep API response types in sync with your DB schema?"
Round: TS. Testing: source-of-truth thinking. Anchor: generated [payload-types.ts](../../../payload-types.ts); `DataFromCollectionSlug` plumbing ([collections/config/types.ts](../../../packages/payload/src/collections/config/types.ts)).
Junior: write interfaces and be careful.
Mid: codegen from one source (config/schema); cites Payload/Prisma/tRPC as the family.
Senior: where codegen fails — runtime-dynamic shapes (select projections) need mapped types: [create.ts#L64-L69](../../../packages/payload/src/collections/operations/create.ts#L64-L69) returns `TransformCollectionWithSelect<TSlug, TSelect>` so the *projection* narrows the type; and drift detection (type tests in CI — tstyche here).

## Q9: "Explain discriminated unions with a production example."
Testing: TS modeling. Anchor: the `Field` union ([fields/config/types.ts](../../../packages/payload/src/fields/config/types.ts)); `boolean | Where` access results narrowed by a type guard ([combineQueries.ts#L15](../../../packages/payload/src/database/combineQueries.ts#L15)).
Junior: tagged union definition.
Mid: the field union drives schema/UI/validation walkers, each narrowing on `type`.
Senior: the expression problem — adding a union member touches every walker; when that cost dominates, consider interfaces+registration instead.

## Q10: "`unknown` vs `any` — when does it actually matter?"
Testing: type discipline. Anchor: `catch (err)` handling routed through typed helpers; `JsonObject` interior vs typed edges ([03-type-system](../02-stack-and-language-mastery/03-type-system-and-contracts.md)).
Junior: "any disables checks."
Mid: any *spreads* through everything it touches; unknown forces one narrowing at the boundary.
Senior: strategic looseness — Payload types edges precisely and interiors loosely (field walkers on JsonObject); knowing *where* to spend type precision is the skill.

## Q11: "When are non-null assertions acceptable?"
Testing: pragmatism vs safety. Anchor: `overrideAccess!` etc. in [create.ts](../../../packages/payload/src/collections/operations/create.ts); the better shape `MarkRequired` in [initTransaction.ts#L10](../../../packages/payload/src/utilities/initTransaction.ts#L10).
Junior: "never" or "whenever it compiles".
Mid: acceptable when an invariant established elsewhere (sanitization) guarantees presence — but the invariant lives outside the types.
Senior: prefer types that carry the invariant (sanitized-shape types); assertions are debt with a comment-shaped IOU.

## Q12: "How does build caching work in a monorepo, and how does it break?"
Round: tooling. Testing: systems thinking about builds. Anchor: [turbo.json](../../../turbo.json), `build:core` filters ([package.json](../../../package.json)).
Junior: "turbo caches builds."
Mid: hash of inputs → cached outputs; breaks via undeclared inputs (env vars, generated files) or wrong dependsOn.
Senior: cache poisoning symptoms, `--force` escape hatch, remote-cache tradeoffs; why repo scripts run turbo only from root.

## Q13: "How do you stop server-only code reaching the browser bundle?"
Testing: module-graph understanding. Anchor: exports maps + no-barrel rule + `exports/client` imports ([CLAUDE.md](../../../CLAUDE.md) RSC rules).
Junior: "use 'use client'".
Mid: package exports as the boundary; barrels defeat tree-shaking and drag imports across.
Senior: dev/prod divergence — these failures only appear in prod builds, hence `pnpm dev:prod` testing; lint rules make the boundary enforceable, not aspirational.

## Q14: "What Node version features would you actually use?" (conversation starter)
Testing: currency without trivia. Anchor: repo requires Node ≥ 24.15 ([package.json](../../../package.json)); native fetch/undici used directly ([safeFetch.ts#L5](../../../packages/payload/src/uploads/safeFetch.ts#L5)).
Mid: undici agents/dispatchers (the SSRF interceptor is built on them), AbortSignal timeouts, structuredClone.
Senior: picks features by *problem* (dispatcher-level egress control impossible with old request libs) — not by novelty.
