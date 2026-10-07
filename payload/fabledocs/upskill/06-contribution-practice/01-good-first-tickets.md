# Good First Tickets (Junior)

Eighteen tickets, spread across subsystems. Format is compressed; expand any into the full template from the [prompt conventions](../README.md) when you work it. Estimated times assume the fast-track setup is done.

Common template fields that apply to all: *Why good*: small blast radius, follows an existing pattern, testable in one suite. *Rejection risks*: no test, drive-by refactors bundled in, breaking a public contract without discussion.

---

## Ticket 1: Fix the method-override URL rebuild (REAL BUG CANDIDATE)
Difficulty: Easy-Medium — 2-4h. Skills: URL handling, regression tests.
Story: As an API consumer using `X-Payload-HTTP-Method-Override` with a JSON body, I want `fallbackLocale` honored so overridden GETs behave like real GETs.
Anchors first: [handleEndpoints.ts#L96-L108](../../../packages/payload/src/utilities/handleEndpoints.ts#L96-L108) — L106 uses `data.depth` for `fallbackLocale`, and appends `&` without `?` when only fallbackLocale present.
Plan: build query via `URLSearchParams`; cover 4 cases (locale only / fallback only / both / neither) in an int test near [test/localization](../../../test/localization).
What could go wrong: other params depend on the old (broken) behavior — check usages ([packages/ui Relationship field](../../../packages/ui/src/fields/Relationship)); confirm current failure with a repro test *first*.
Review questions: is there an existing helper (`qs-esm` is the repo convention) I should use?
Interview story potential: "found and fixed a real routing bug in a 30k-star repo by reading slowly."

## Ticket 2: JSDoc the `Access` type's return semantics
Difficulty: Easy — 1-2h. Skills: types-as-docs.
Story: as a config author I want the `boolean | Where` contract explained where my editor shows it.
Anchors: [executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42); Access type in [config/types.ts](../../../packages/payload/src/config/types.ts).
Plan: JSDoc with the three return shapes + the no-function default (logged-in). Rejection risk: repo prefers docs *justified beyond the signature* — keep it tight.
Interview story: "improved DX at the exact point of a common security misunderstanding."

## Ticket 3: Add a test asserting `totalDocs` under where-constraint access
Difficulty: Easy — 2h. Skills: int tests, RLS.
Anchors: [test/access-control/int.spec.ts](../../../test/access-control/int.spec.ts); [combineQueries.ts](../../../packages/payload/src/database/combineQueries.ts#L8-L22).
Plan: recipe 4 from [writing-tests](../05-quality-engineering/02-writing-tests-here.md) if no equivalent exists (search first!).
Interview story: "added a pagination-leak regression test for row-level security."

## Ticket 4: Improve the error message when `schemaPath` is missing
Difficulty: Easy — 1-2h.
Anchors: [buildFormState.ts#L157-L159](../../../packages/ui/src/utilities/buildFormState.ts#L157-L159) — include the nearest known paths or the collection slug in the thrown message.
Rejection risk: message strings are matched at [buildFormState.ts#L74](../../../packages/ui/src/utilities/buildFormState.ts#L74-L78) — keep the matched prefix stable.
Interview story: "made a cryptic framework error self-diagnosing."

## Ticket 5: Unit tests for `generateCookie` SameSite/Secure coupling
Difficulty: Easy — 1-2h.
Anchors: [cookies.ts#L28-L111](../../../packages/payload/src/auth/cookies.ts#L28-L111), existing [cookies.spec.ts](../../../packages/payload/src/auth/cookies.spec.ts).
Plan: add cases pinning L50 (`None` forces Secure) if absent.
Interview story: "pinned a browser-platform rule with a characterization test."

## Ticket 6: Document the jobs `run` endpoint's access default for cron setups
Difficulty: Easy — 2h. Docs-only.
Anchors: [run.ts#L11-L35](../../../packages/payload/src/queues/endpoints/run.ts#L11-L35), [defaults.ts#L57-L61](../../../packages/payload/src/config/defaults.ts#L57-L61); docs live in [docs/jobs-queue](../../../docs).
Plan: a "Securing the run endpoint" docs section with a CRON_SECRET access example.
Interview story: "closed a docs gap where a default could surprise operators."

## Ticket 7: Add `hasNextPage` assertions to a pagination test
Difficulty: Easy — 1h. Anchors: [find.ts#L128-L141](../../../packages/payload/src/collections/operations/find.ts#L128-L141) (the fabricated empty page) — assert its exact shape when access returns false with `disableErrors`.
Interview story: "tested the deny-path response contract, not just happy paths."

## Ticket 8: Type the `run` endpoint's query params as a shared type
Difficulty: Easy-Medium — 2-3h.
Anchors: [run.ts#L37-L49](../../../packages/payload/src/queues/endpoints/run.ts#L37-L49) inline type; same shape in [handleSchedules.ts](../../../packages/payload/src/queues/endpoints/handleSchedules.ts).
Plan: extract to a shared type; no behavior change. Rejection risk: pure-churn refactors need a motivation line — DRY between two endpoints is it.
Interview story: small, but demonstrates contract extraction.

## Ticket 9: Add a `mimeTypeValidator` test for wildcard types
Difficulty: Easy — 1-2h. Anchors: [mimeTypeValidator.ts#L5-L18](../../../packages/payload/src/uploads/mimeTypeValidator.ts#L5-L18), [mimeTypeValidator.spec.ts](../../../packages/payload/src/uploads/mimeTypeValidator.spec.ts), [validateMimeType.ts](../../../packages/payload/src/utilities/validateMimeType.ts).
Plan: cover `image/*` patterns, empty filename bypass (L8-9 — is skipping validation when no filename correct? if surprising, ask in an issue, don't "fix").
Interview story: "questioned an edge case instead of silently changing it."

## Ticket 10: Translation key for a hardcoded English string
Difficulty: Easy — 2h. Skills: i18n pipeline.
Plan: find a hardcoded admin-UI string (grep for user-facing literals in [packages/ui/src/elements](../../../packages/ui/src/elements)); add to [packages/translations/src/languages/en.ts](../../../packages/translations/src/languages), run `pnpm run translateNewKeys` (needs key) or add en only per contrib norms.
Interview story: "learned a 40-language i18n pipeline end to end."

## Ticket 11: Add missing `afterEach` cleanup to a test suite
Difficulty: Easy — 1-2h. Anchors: repo test rules in [CLAUDE.md](../../../CLAUDE.md); hunt a suite creating docs without cleanup (grep `payload.create` in `int.spec.ts` files, compare against createdIDs patterns).
Interview story: "fixed test pollution that caused order-dependent flakes."

## Ticket 12: Improve `safeFetch` error for redirect responses
Difficulty: Medium — 3-4h.
Anchors: [safeFetch.ts#L85-L110](../../../packages/payload/src/uploads/safeFetch.ts#L85-L110) — with `redirect: 'manual'`, a 3xx comes back as-is; callers may see confusing failures.
Plan: investigate what [getExternalFile.ts](../../../packages/payload/src/uploads/getExternalFile.ts) does with a 3xx; if it throws generically, add a "redirects are not followed for security" message + test.
Interview story: "improved the failure UX of a security control without weakening it."

## Ticket 13: Add an int test for login normalization (email case/trim)
Difficulty: Easy — 2h. Anchors: [login.ts#L113-L118](../../../packages/payload/src/auth/operations/login.ts#L113-L118); `test/auth/int.spec.ts` (upstream; stripped from this snapshot by the security filter — use [test/auth/e2e.spec.ts](../../../test/auth/e2e.spec.ts) and [test/auth/removed-token/int.spec.ts](../../../test/auth/removed-token/int.spec.ts) here).
Plan: create user with mixed-case email; login with padded uppercase; expect success (verify not already covered).
Interview story: canonical "boundary normalization" test story.

## Ticket 14: Document `depth` cost in the Local API docs
Difficulty: Easy — 2h. Anchors: [dataloader.ts#L13-L20](../../../packages/payload/src/collections/dataloader.ts#L13-L20); docs under [docs/local-api](../../../docs).
Plan: short "depth and performance" note with the fan-out example from [04-performance-thinking.md](../05-quality-engineering/04-performance-thinking.md).
Interview story: "turned a perf investigation into docs."

## Ticket 15: Admin UI — show queue name on the jobs list view
Difficulty: Medium — 3-5h. Skills: collection admin config.
Anchors: jobs collection definition [queues/config/collection.ts](../../../packages/payload/src/queues/config/collection.ts) — add `queue` to `admin.defaultColumns` if absent.
What could go wrong: users override the jobs collection (`jobsCollectionOverrides`, [sanitize.ts#L393-L397](../../../packages/payload/src/config/sanitize.ts#L393-L397)) — additive default only.
Interview story: "shipped a small admin UX improvement through a config-injection system."

## Ticket 16: Add a test for `enforceMaxVersions`
Difficulty: Medium — 3h. Anchors: [saveVersion.ts#L140-L151](../../../packages/payload/src/versions/saveVersion.ts#L140-L151); [test/versions](../../../test/versions).
Plan: set `versions.max: 2`, save 4 times, assert count==2 and *newest* retained (search suite first — may exist; then pick an uncovered nuance, e.g. autosave interplay).
Interview story: "tested a retention policy's edge cases."

## Ticket 17: Clarify `initTransaction`'s JSDoc on the Promise-typed ID
Difficulty: Easy — 1h. Anchors: [initTransaction.ts#L5-L17](../../../packages/payload/src/utilities/initTransaction.ts#L5-L17).
Plan: document the "why" (racing initializers) with a two-line example. Small, but touches subtle code — perfect learning ticket.
Interview story: "documented a concurrency pattern I had to fully understand first."

## Ticket 18: Reproduce-and-report drill — pick any open GitHub issue
Difficulty: Medium — half a day. Skills: the whole [maintainer-communication](../07-career-and-collaboration/03-maintainer-communication.md) toolkit.
Plan: pick a recent bug issue; build a minimal repro as a `test/<suite>` config; post findings (repro or can't-repro with environment details).
Interview story: the strongest one here — "triaged real issues in a major OSS project; my repro became the regression test."

---

**Self-check before opening any PR**: the [pre-merge security checklist](../05-quality-engineering/05-security-checklist.md), a passing targeted suite (`pnpm run test:int <suite>`), lint clean, PR body per [07-.../02-writing-prs-and-rfcs.md](../07-career-and-collaboration/02-writing-prs-and-rfcs.md).
