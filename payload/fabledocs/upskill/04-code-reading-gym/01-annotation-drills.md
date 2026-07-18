# Annotation Drills

For each excerpt: open the file, and write down — **inputs** (and who controls them), **outputs**, **dependencies**, **invariants** (what must always hold), **side effects**, **failure modes**. Then grade against the rubric.

Grading rubric (applies to all drills):
- **Basic**: correct inputs/outputs, one failure mode.
- **Solid**: names the invariant explicitly, distinguishes user-controlled from system-controlled inputs, two+ failure modes.
- **Strong**: identifies who *else* depends on this behavior (blast radius), proposes the test that pins it, and spots the non-obvious detail listed under "the detail".

---

## Drill 1 — [executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42)
The authorization kernel.
**The detail**: with no access function, `req.user` presence alone grants access (L34-36) — the *absence of config* is itself a policy. Also: `disableErrors` changes the failure *shape* (return `false` vs throw), which is why list reads silently filter while single-doc reads 403.

## Drill 2 — [initTransaction.ts#L9-L35](../../../packages/payload/src/utilities/initTransaction.ts#L9-L35)
**The detail**: `req.transactionID` is assigned a *Promise* synchronously (L25) before any await resolves — that synchronous assignment is the mutual-exclusion mechanism. Return value `true` = "you own the commit".

## Drill 3 — [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22)
**The detail**: `access === true` contributes *nothing* to the query (only `Where` results are pushed) — correct, because `true` means unconstrained. If someone "simplified" the guard away, boolean `true` would break query building; the type guard is load-bearing.

## Drill 4 — [checkLoginPermission + failure path, login.ts#L57-L69 & L221-L243](../../../packages/payload/src/auth/operations/login.ts#L57-L69)
**The detail**: after a failed password, attempts are incremented and the lock is **re-checked** (L234-239) because parallel failures may have crossed the threshold between read and write. The comment at L52-56 assigns ownership of locking. Failure modes include: same error for missing user and wrong password (enumeration defense — deliberate).

## Drill 5 — [jwt.ts#L77-L133](../../../packages/payload/src/auth/strategies/jwt.ts#L77-L133)
**The detail**: three separate paths return `autoLogin(...)` (no token L87-90, unverified/missing user L121-126, *any thrown error* L127-132). autoLogin itself is config-gated (L25-32), so in production it returns `{user: null}` — but the *structure* means a DB outage during `findByID` authenticates you as nobody rather than erroring. Is that right? Argue both ways.

## Drill 6 — [dataloader.ts#L49-L133](../../../packages/payload/src/collections/dataloader.ts#L49-L133)
**The detail**: the batch key is the *entire* find-args tuple including `overrideAccess` and `showHiddenFields` — batching across different privilege contexts would leak data between them. Security encoded in a cache key.

## Drill 7 — [saveVersion.ts#L64-L126](../../../packages/payload/src/versions/saveVersion.ts#L64-L126)
**The detail**: `shouldUpdate` only overwrites the latest version if it was *itself* an autosave (L81) — a manual save is never silently clobbered by autosave. That single predicate is the difference between "autosave" and "data loss".

## Drill 8 — [safeFetch.ts#L67-L111](../../../packages/payload/src/uploads/safeFetch.ts#L67-L111)
**The detail**: errors from inside the dispatcher arrive wrapped ("fetch error") with the real message on `error.cause` (L92-95) — error *translation* at a boundary so callers see "Blocked unsafe attempt" not undici internals. Also `redirect: 'manual'` (L88): the redirect isn't followed-and-checked; it's simply not followed.

## Drill 9 — [run.ts#L12-L69](../../../packages/payload/src/queues/endpoints/run.ts#L12-L69)
**The detail**: query params arrive as strings — `allQueues` compares against `'false'` (L55), `limit` goes through `Number()` + `isNaN` (L71-73). String-typed booleans at HTTP boundaries are a classic bug source; this file handles them explicitly. And the endpoint is GET *on purpose* (comment L6-10) for Vercel Cron.

## Drill 10 — [buildFormStateHandler, buildFormState.ts#L60-L86](../../../packages/ui/src/utilities/buildFormState.ts#L60-L86)
**The detail**: the auth check (`canAccessAdmin`, L67) happens in the *handler wrapper*, not in `buildFormState` itself — so any other caller of the inner function inherits **no** auth. Fine while all callers are trusted; a refactor exporting the inner function to a new surface would silently drop the guard. That layering choice is the annotation's real lesson.
