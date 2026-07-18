# Mid-Level Feature Tickets

Twelve cross-layer tickets. **Rule: write a half-page design note before coding** (data model → API → UI → tests → risk → rollback). Each ticket lists Risk and Rollback explicitly — practicing that habit is the point. Several would need maintainer buy-in via an issue first; treat the design note as that issue draft.

---

## Ticket M1: Post-commit side-effect hook (`afterCommit`)
Skills: transactions, hook pipeline, API design. ~1 week.
Story: as a plugin author I want a hook that fires only after the transaction commits, so emails/webhooks can't fire for rolled-back writes.
Anchors: commit points in operations ([create.ts](../../../packages/payload/src/collections/operations/create.ts) end + [commitTransaction.ts](../../../packages/payload/src/utilities/commitTransaction.ts)); email-in-tx issue at [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362).
Design questions: queue effects on `req`? What if commit succeeds but the process dies pre-flush (document at-most-once)? Hook args (doc snapshot, operation)?
Tests: forced-rollback asserts hook never fired; success asserts once.
Risk: subtle contract addition to every operation. Rollback: additive — unused hook is inert.
Interview story potential: "designed transactional side-effect semantics for a framework" — a system-design story in miniature.

## Ticket M2: Structured audit log plugin
Skills: plugin system, hooks, collection injection. ~1 week.
Story: as a compliance-minded team I want who-changed-what records.
Anchors: plugin shape ([packages/plugin-search](../../../packages/plugin-search) as template); config injection pattern ([sanitize.ts#L391-L405](../../../packages/payload/src/config/sanitize.ts#L391-L405)).
Plan: plugin injects an `audit-log` collection + afterChange/afterDelete hooks (with `req` for atomicity!); access: admin-read-only.
Risk: write amplification on hot collections — make per-collection opt-in. Rollback: remove plugin; data remains (harmless).
Interview story: "built an audit system; the interesting part was transactional integrity of the log."

## Ticket M3: `X-Total-Count` header option for REST list endpoints
Skills: REST contracts, backwards compatibility. ~2-3 days.
Anchors: REST find endpoint under [packages/payload/src/collections/endpoints](../../../packages/payload/src/collections/endpoints); pagination shape [find.ts#L128-L141](../../../packages/payload/src/collections/operations/find.ts#L128-L141).
Design note must answer: opt-in flag where (config vs query)? Interaction with `pagination: false`? Cache implications?
Risk: minimal; additive header. Rollback: remove header.
Interview story: "extended a public API contract without breaking clients."

## Ticket M4: Login-attempt observability
Skills: logging, security ops. ~2-3 days.
Story: operators need failed-login visibility (Scenario 4 in [debugging](../05-quality-engineering/03-systematic-debugging.md)).
Anchors: [login.ts#L226-L243](../../../packages/payload/src/auth/operations/login.ts#L226-L243); the swallowing catch [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132).
Plan: debug-level structured logs (no PII beyond user id/slug) on failed attempts, lockouts, and token-verify failure *classes* before the catch returns null.
Risk: log-volume; PII review. Rollback: log-level gate.
Interview story: "made silent auth failures diagnosable."

## Ticket M5: Draft-preview access recipe + test suite
Skills: authz design, versions. ~3 days.
Story: preview unpublished content safely (the right version of Kata 7's wrong PR).
Anchors: draft read branch [find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201); live-preview packages ([packages/live-preview](../../../packages/live-preview)).
Plan: worked example (docs + test) of token-scoped draft read access — access function checking a signed preview token from `req`.
Risk: docs+test only. Rollback: n/a.
Interview story: "designed a preview-token authz scheme instead of bypassing access control."

## Ticket M6: Stalled-job reaper
Skills: async reliability. ~1 week. Needs maintainer discussion.
Story: jobs stuck in a processing state after a crash should retry or fail visibly.
Anchors: [runJobs](../../../packages/payload/src/queues/operations/runJobs/index.ts) claiming/status writes (*investigate exact fields first*); job stats global ([sanitize.ts#L376-L389](../../../packages/payload/src/config/sanitize.ts#L376-L389)).
Plan: on run, jobs "processing" longer than `stallTimeout` are re-queued (attempt++) or errored; timeout per task config.
Tests: simulate crash by writing a processing-state doc directly; assert reap.
Risk: reaping a *live* slow job = double execution — require idempotency docs; conservative default timeout. Rollback: feature-flag off.
Interview story: strong distributed-systems story — "designed crash recovery for a DB-backed queue."

## Ticket M7: Per-collection `maxLimit` for list queries
Skills: API hardening. ~3 days.
Anchors: limit handling [find.ts#L148-L150](../../../packages/payload/src/collections/operations/find.ts#L148-L150).
Design note: cap `limit` (and forbid `limit=0`?) per collection config; interaction with Local API (`overrideAccess` callers exempt?); GraphQL parity.
Risk: breaking existing high-limit consumers — default `undefined` (off). Rollback: config removal.
Interview story: "added abuse-resistance to a public API with zero default breakage."

## Ticket M8: Admin UI — bulk re-run failed jobs
Skills: RSC + client components, server functions. ~1 week.
Anchors: jobs collection admin ([queues/config/collection.ts](../../../packages/payload/src/queues/config/collection.ts)); list-view custom actions in [packages/ui](../../../packages/ui) (find an existing bulk action to copy); server-function auth pattern [buildFormState.ts#L60-L86](../../../packages/ui/src/utilities/buildFormState.ts#L60-L86).
Plan: list action "retry selected" → server function (auth: jobs.access.run!) flips status/attempts.
Risk: retrying non-idempotent tasks — confirm dialog + docs. Rollback: UI-only, remove component.
Interview story: full-stack feature with an authz-sensitive server function.

## Ticket M9: `payload.db` contract conformance test kit
Skills: adapter contract, test architecture. ~2 weeks. Discussion required.
Anchors: [database/types.ts](../../../packages/payload/src/database/types.ts); db-matrix scripts (`test:int:postgres|sqlite`).
Plan: a reusable spec suite third-party adapter authors run against their adapter (transactions optionality, pagination, version methods).
Risk: none to core; the kit encodes today's implicit contract — wording matters. Rollback: n/a (new package/dir).
Interview story: "turned an implicit interface contract into executable conformance tests" — senior-adjacent.

## Ticket M10: Upload URL fetch timeout + size cap
Skills: security hardening, streams. ~3-4 days.
Anchors: [safeFetch.ts](../../../packages/payload/src/uploads/safeFetch.ts), [getExternalFile.ts](../../../packages/payload/src/uploads/getExternalFile.ts) (*verify current timeout/size behavior first* — the [side-effects doc](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md) flags it as investigate).
Plan: AbortSignal timeout + content-length/stream-size cap with config knobs; tests with a slow/huge mock server.
Risk: breaking legit large fetches — generous defaults. Rollback: config default = old behavior.
Interview story: "hardened an egress path against resource exhaustion."

## Ticket M11: Field-level `readAfterWrite` consistency test matrix for localization
Skills: localization, DB matrix. ~3 days.
Anchors: locale handling in create ([create.ts#L246-L272](../../../packages/payload/src/collections/operations/create.ts#L246-L272)); [test/localization](../../../test/localization).
Plan: table-driven tests: write locale X with fallback Y, read every combination; run on mongo+postgres.
Risk: none — tests. Interview story: "systematized cross-engine consistency testing for i18n data."

## Ticket M12: Eslint rule — Local API calls in hooks must pass `req`
Skills: AST tooling, DX. ~1 week. Discussion required.
Anchors: [packages/eslint-plugin](../../../packages/eslint-plugin) (existing custom rules as templates); the invariant from [initTransaction.ts](../../../packages/payload/src/utilities/initTransaction.ts).
Plan: rule detects `payload.(create|update|delete|find)` inside hook function bodies without `req` in the options object; autofix suggests adding it.
Risk: false positives (intentional out-of-tx calls) — `warn` level + disable-comment guidance. Rollback: rule off.
Interview story: "encoded a team convention into tooling — eliminated a whole bug class."

---

**Design-note rubric** — Basic: layers listed. Solid: failure modes + test plan per layer. Strong: rollback story, back-compat analysis, and an explicit "what would make a maintainer reject this" line. That final line is the habit that gets you trusted with bigger scopes.
