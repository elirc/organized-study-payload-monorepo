# Architecture Critique

An honest assessment, written as if I owned this codebase for the next three months. This file doubles as system-design interview material — cross-linked from [08-interview-prep/04-system-design-from-this-repo.md](../08-interview-prep/04-system-design-from-this-repo.md).

## Strongest design choices

1. **Access-as-query** ([executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42) + [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22)). Row-level security composed into pagination-correct queries at one choke point. Most CRUD apps get this wrong; this is the repo's crown jewel.
2. **One operation layer under three transports** — REST/GraphQL/Local cannot drift in security behavior. ([01-boundaries-and-layers.md](01-boundaries-and-layers.md))
3. **Config compiles to everything** — schema, APIs, admin UI, and *types* from one source of truth; system features (jobs, locks, preferences) injected as ordinary collections ([sanitize.ts#L350-L428](../../../packages/payload/src/config/sanitize.ts#L350-L428)) so they inherit CRUD/authz/admin for free.
4. **Socket-layer SSRF defense** ([safeFetch.ts#L35-L59](../../../packages/payload/src/uploads/safeFetch.ts#L35-L59)) — security engineering above the industry norm for CMS-class software.
5. **The test lab structure** — every feature is a bootable mini-CMS in [test/](../../../test) used by dev server, integration tests, and e2e alike. Reproductions are one directory away. This is the most copyable idea in the repo.

## Risks and tradeoffs (prioritized, evidence-first)

| # | Risk | Evidence | Severity |
| --- | --- | --- | --- |
| 1 | `overrideAccess` defaults to `true` in the Local API — every custom endpoint/server function is one missing option away from an authz bypass | [CLAUDE.md](../../../CLAUDE.md) calls it out as the canonical mistake; checks are `if (!overrideAccess)` throughout ([create.ts#L155](../../../packages/payload/src/collections/operations/create.ts#L155-L157)) | High (ecosystem-wide foot-gun, by design) |
| 2 | Side effects inside open transactions: verification email at [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362); file writes L278-280 | Read of operation sequence; commit happens after | Medium (consistency + connection-hold) |
| 3 | Method-override URL rebuild: `fallbackLocale=${data.depth}` and `&` without `?` | [handleEndpoints.ts#L96-L107](../../../packages/payload/src/utilities/handleEndpoints.ts#L96-L107) — *confirmed by reading; not run*. Tracing further: the rebuilt `url` only feeds `new Request(url, …)` (L110-L116) and the recursive `handleEndpoints` call passes `path` explicitly (L123-L129), so routing survives; the damage is to query parsing in `createPayloadRequest` (`fallbackLocale` read at [createPayloadRequest.ts#L78-L80](../../../packages/payload/src/utilities/createPayloadRequest.ts#L78-L80)): fallback-only bodies append `&fallbackLocale=` to a query-less URL (never parsed), any body sets it to `data.depth`, and if `request.url` already had a query string, `?locale=` produces a second `?` | Medium-low (feature-specific) |
| 4 | Fail-open shape at queue endpoint: `access?.run ?? (() => true)` relies on defaults.ts always installing `defaultAccess` | [run.ts#L24](../../../packages/payload/src/queues/endpoints/run.ts#L24) vs [defaults.ts#L57-L61, L135-L143](../../../packages/payload/src/config/defaults.ts#L57-L61) | Low today, regression-prone |
| 5 | Convention-held invariants: atomicity depends on every hook author passing `req` | [initTransaction.ts](../../../packages/payload/src/utilities/initTransaction.ts) design | Medium (documented, still bites) |
| 6 | Adapter contract breadth: every core feature × 5 adapters | [database/types.ts](../../../packages/payload/src/database/types.ts) | Strategic cost, not a bug |
| 7 | Broad catch in JWT strategy converts *any* verification failure into anonymous/auto-login | [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132) | Low (correct for bad tokens; masks infra errors — *investigate* which failures land here) |
| 8 | Form-state round-trips scale with editor activity and field count | [buildFormState.ts](../../../packages/ui/src/utilities/buildFormState.ts); perf suites exist ([test/field-perf](../../../test/field-perf)) | Known, actively managed |

## What I'd change owning this for 3 months

1. **Post-commit effect dispatcher (outbox-lite).** Collect side effects (email first) during operations; flush after `commitTransaction`. Migration path: introduce `req.enqueueAfterCommit(fn)`, move `sendVerificationEmail` behind it, feature-flag, then migrate plugins. Test strategy: integration test asserting no email on forced commit failure (today's behavior would fail this test — write it first as characterization). Rollback: flag off.
2. **Fail-closed queue access fallback.** Change [run.ts#L24](../../../packages/payload/src/queues/endpoints/run.ts#L24) to default-deny with an explicit error message pointing at `jobs.access.run`. Blast radius: only misconfigured setups that today silently allow; a breaking-change note suffices. Test: unit test with a config lacking defaults.
3. **Fix the method-override URL rebuild** ([handleEndpoints.ts#L102-L107](../../../packages/payload/src/utilities/handleEndpoints.ts#L102-L107)): use `URLSearchParams`, correct field, add the missing `?` case; regression tests for locale-only, fallback-only, both, neither. Small, safe, high-confidence PR.
4. **Lint rule for `req` propagation**: an eslint rule (the repo already ships a custom plugin — [packages/eslint-plugin](../../../packages/eslint-plugin)) warning when a Local API call inside a hook body lacks `req`. Converts a convention-invariant into tooling.
5. **Document claiming semantics for concurrent job runners** (or add `FOR UPDATE SKIP LOCKED`-style claiming on SQL): first *measure* double-run frequency with two concurrent pollers in an integration test; decide from evidence.

Each proposal names its migration path and test strategy — that's the difference between critique and complaint, and it's exactly the format a system-design interviewer wants when they ask "what would you improve?"

## Confirmed vs hypotheses

- **Confirmed by reading**: items 1 (by design, documented), 3 (code reads wrong; runtime untested), 4 (shape as described).
- **Hypotheses needing measurement**: transaction-window connection pressure (2), job double-runs (5), JWT catch masking infra failures (7).

Full table with likelihood/impact: [09-reference/risk-register.md](../09-reference/risk-register.md).

## Drill

Pick risk #2 and argue the *maintainers'* side: why might email-in-transaction be the right call? (Simplicity; failure is rare; an outbox adds a table, a consumer, and new failure modes; verification emails are resendable.) Being able to steelman the current design is what separates critique from noise — and it's a devastatingly good interview move.
