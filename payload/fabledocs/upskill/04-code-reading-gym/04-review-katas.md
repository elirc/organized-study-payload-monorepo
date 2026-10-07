# Review Katas

Nine fake PRs. For each: read the intent and diff summary, list findings as **Blocking / Important / Optional**, then compare. Write your review comments in full sentences — tone is graded too. All diffs are fake; the "files this resembles" anchors are real.

---

## Kata 1: "Add company dashboard endpoint"

Author intent: custom endpoint returning all documents for the admin dashboard.
Fake diff summary: adds a custom endpoint calling `payload.find({ collection: 'invoices', limit: 0 })`, returns JSON.
Files this resembles: custom endpoints in [test/endpoints](../../../test/endpoints); guidance in [CLAUDE.md](../../../CLAUDE.md).
Expected findings — **Blocking**: no `overrideAccess: false` / no `user` → returns every tenant's invoices to any caller; endpoint itself has no auth check. **Important**: `limit: 0` (unbounded) on a growing collection. **Optional**: response envelope shape; naming.
Good review comment example:
> This runs with access control disabled (Local API default), so any caller gets all invoices. Can we pass `overrideAccess: false` and `user` from `payload.auth(...)`, and cap `limit`? See the security note in CLAUDE.md — happy to pair on it.

## Kata 2: "Speed up dataloader with Promise.all"

Author intent: parallelize the batched finds for performance.
Fake diff summary: replaces the `for...of await` in the loader flush with `Promise.all(batches.map(...))`.
Files this resembles: [dataloader.ts#L91-L133](../../../packages/payload/src/collections/dataloader.ts#L91-L133).
Expected findings — **Blocking**: batches can share `req.transactionID`; parallel queries on one transaction session will interleave/hang — the existing comment ("so as to not hang transactions") documents exactly this. **Important**: no benchmark attached to a performance PR. **Optional**: could parallelize only batches with *no* transactionID — a real improvement if measured.
Good review comment: cite the comment at L91, ask for a benchmark and a transactional test (two batched populates inside one `payload.db` transaction).

## Kata 3: "Send welcome email after signup"

Author intent: email new users on create.
Fake diff summary: adds `await sendWelcomeEmail(doc)` inside an `afterChange` hook; wraps in `try { } catch { }` "so signup never fails".
Files this resembles: [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362) (email placement), hook wiring [create.ts#L215-L227](../../../packages/payload/src/collections/operations/create.ts#L215-L227).
Expected findings — **Blocking**: none strictly, but… **Important**: email sends inside the open transaction (commit can still fail → ghost email; slow SMTP holds the tx); silent `catch {}` means delivery failures are invisible — log at minimum ([logger contract](../../../CLAUDE.md): `payload.logger.error({ err, msg })`); duplicate sends on retried operations (no idempotency). **Optional**: queue it as a job instead ([payload.jobs.queue](../../../packages/payload/src/queues/localAPI.ts)).

## Kata 4: "Fix flaky login test"

Author intent: stabilize a lockout test.
Fake diff summary: adds `await sleep(500)` before assertions; bumps test timeout.
Files this resembles: `test/auth/int.spec.ts` (upstream; stripped from this snapshot by the security filter — use [test/auth/e2e.spec.ts](../../../test/auth/e2e.spec.ts) and [test/auth/removed-token/int.spec.ts](../../../test/auth/removed-token/int.spec.ts) here), lockout logic [login.ts#L224-L243](../../../packages/payload/src/auth/operations/login.ts#L224-L243).
Expected findings — **Blocking**: sleeps mask the race instead of removing it; the flake likely comes from parallel attempt increments — the *product* handles this (re-check at L234-239), the test should await the actual condition (poll the user doc's `loginAttempts`) or serialize its attempts. **Important**: violates repo test rules (self-contained, no timing games; see [CLAUDE.md](../../../CLAUDE.md) testing section). **Optional**: name the test after behavior, not "fix flake".

## Kata 5: "Add `status` filter to jobs run endpoint"

Author intent: let callers run only jobs of a given status.
Fake diff summary: reads `req.query.status`, interpolates into the jobs query object without validation; also changes the access fallback to `?? (() => true)` "to match run.ts".
Files this resembles: [run.ts#L37-L55](../../../packages/payload/src/queues/endpoints/run.ts#L37-L55), [defaults.ts#L135-L143](../../../packages/payload/src/config/defaults.ts#L135-L143).
Expected findings — **Blocking**: spreading a duplicated fail-open default to a new endpoint (the existing one is only safe because defaults.ts installs `defaultAccess`; copying the `?? true` pattern multiplies the regression surface). **Important**: unvalidated status string (use the known enum); missing test. **Optional**: document the new param in the response.

## Kata 6: "Simplify cookie helper"

Author intent: reduce branching in `generateCookie`.
Fake diff summary: removes the `secure = secureArg || sameSite === 'None'` coupling (L50) "because callers should decide".
Files this resembles: [cookies.ts#L28-L111](../../../packages/payload/src/auth/cookies.ts#L28-L111).
Expected findings — **Blocking**: browsers *reject* `SameSite=None` without `Secure` — the coupling encodes a platform rule, not a style choice; removing it silently breaks cross-domain auth. **Important**: this is a public behavior change with no test. **Optional**: add a comment stating the browser rule so the next "simplifier" doesn't repeat this.

## Kata 7: "Return drafts in public list API"

Author intent: marketing wants to preview unpublished posts on staging.
Fake diff summary: changes the site's list fetch to `payload.find({ ..., draft: true, overrideAccess: true })` behind an env check `if (process.env.VERCEL_ENV !== 'production')`.
Files this resembles: draft read path [find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201).
Expected findings — **Blocking**: env-var-gated authz is config-drift-away from leaking drafts in prod; preview should flow through access control (a preview token / logged-in preview mode), not around it. **Important**: `draft: true` + `overrideAccess: true` also bypasses field-level read access. **Optional**: point at live-preview machinery ([packages/live-preview](../../../packages/live-preview)) as the built-in answer.

## Kata 8: "Type-safety: remove non-null assertions from create.ts"

Author intent: replace `overrideAccess!`-style assertions with runtime throws.
Fake diff summary: adds `if (x === undefined) throw new Error(...)` for a dozen args at the top of the operation.
Files this resembles: [create.ts#L64-L121](../../../packages/payload/src/collections/operations/create.ts#L64-L121).
Expected findings — **Important**: the invariants are established by sanitization/local wrappers; runtime throws duplicate that contract in a second place and can *change behavior* for exotic-but-valid calls; better direction is typing the sanitized shapes (`MarkRequired`, as [initTransaction.ts#L10](../../../packages/payload/src/utilities/initTransaction.ts#L10) does) so the compiler carries the invariant. **Optional**: if throws are kept, they must be typed errors, not bare `Error` ([errors/index.ts](../../../packages/payload/src/errors)). Nothing blocking — this is a *direction* conversation; say so kindly.

## Kata 9: "Add index to speed up admin list view"

Author intent: slow list view on a 2M-row collection.
Fake diff summary: adds `index: true` to four fields on a heavily-written collection; no measurements.
Files this resembles: field index options in [fields/config/types.ts](../../../packages/payload/src/fields/config/types.ts); drizzle index creation in [packages/drizzle/src/schema](../../../packages/drizzle/src/schema).
Expected findings — **Important**: no query plan / measurement before or after ("measure first" — [05-quality-engineering/04-performance-thinking.md](../05-quality-engineering/04-performance-thinking.md)); four indexes on a write-heavy table have a write cost; which sort/filter does the list view actually use? On SQL this changes schema → migration needed for existing deploys. **Optional**: composite index may beat four singles. Nothing blocking if measurements arrive.

---

## Grading yourself

Count your findings against each kata's list: **Basic** = you caught the blocking issue. **Solid** = blocking + majority of importants, phrased as questions not verdicts. **Strong** = you also proposed the *test or measurement* that settles each disagreement, and at least one comment acknowledges what the author did well. Review language reference: [07-career-and-collaboration/01-code-review-mindset.md](../07-career-and-collaboration/01-code-review-mindset.md).
