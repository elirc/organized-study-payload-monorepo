# Key Flows

Seven end-to-end traces. These flows rotate through the rest of the curriculum — drills, tickets, and interview cards all reference them. Trace each with the files open.

---

## Flow 1: REST create — `POST /api/posts`

Why this flow matters: it is the canonical write path; every concept (routing, transactions, hooks, access, persistence, versions) appears once, in order.

Open these files first:
- [packages/next/src/routes/rest/index.ts#L8-L48](../../../packages/next/src/routes/rest/index.ts#L8-L48) — Next catch-all → `handleEndpoints`
- [packages/payload/src/utilities/handleEndpoints.ts#L134-L182](../../../packages/payload/src/utilities/handleEndpoints.ts#L134-L182) — URL segments → collection + endpoint
- [packages/payload/src/collections/operations/create.ts#L64-L399](../../../packages/payload/src/collections/operations/create.ts#L64-L399) — the operation

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | next | [rest/index.ts#L36-L45](../../../packages/next/src/routes/rest/index.ts#L36-L45) | Catch-all builds path, delegates | `Request`, `slug[]` | Path encoding |
| 2 | payload | [handleEndpoints.ts#L135-L140](../../../packages/payload/src/utilities/handleEndpoints.ts#L135-L140) | `createPayloadRequest`: runs auth strategies, builds `req` | `PayloadRequest` (`user`, `locale`, i18n) | Strategy misconfig → `user: null` |
| 3 | payload | [create.ts#L73](../../../packages/payload/src/collections/operations/create.ts#L73) | `initTransaction` — new tx unless one exists on `req` | `req.transactionID` | Adapter without `beginTransaction` → no atomicity |
| 4 | payload | [create.ts#L87-L92](../../../packages/payload/src/collections/operations/create.ts#L87-L92) | `beforeOperation` collection hooks may rewrite args | `args` | Hook can bypass caller intent |
| 5 | payload | [create.ts#L155-L157](../../../packages/payload/src/collections/operations/create.ts#L155-L157) | `executeAccess` for `create` unless `overrideAccess` | `true`/throw | Skipped entirely when overridden |
| 6 | payload | [create.ts#L163-L176](../../../packages/payload/src/collections/operations/create.ts#L163-L176) | `generateFileData` (upload collections) | data + files | Mime spoofing → see Flow 6 |
| 7 | payload | [create.ts#L182-L244](../../../packages/payload/src/collections/operations/create.ts#L182-L244) | `beforeValidate` + `beforeChange` (field walkers validate every field) | mutated `data` | Field hook ordering |
| 8 | payload | [create.ts#L298-L317](../../../packages/payload/src/collections/operations/create.ts#L298-L317) | Auth collection → `registerLocalStrategy` (hash password); else `payload.db.create` | DB doc | `payload.db.*` skips all of the above if called directly |
| 9 | payload | [create.ts#L334-L346](../../../packages/payload/src/collections/operations/create.ts#L334-L346) | `saveVersion` snapshot if versions enabled | version row | Same tx — atomic |
| 10 | payload | [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362) | Verification email sent **inside the transaction window** | — | *Possible risk*: email sent, then commit fails → email for a user that never existed |
| 11 | payload | [create.ts#L368-L399](../../../packages/payload/src/collections/operations/create.ts#L368-L399) | `afterRead` field walker + hooks shape the response (hide hidden fields, populate) | response doc | Depth/populate cost |
| 12 | payload | end of op | `commitTransaction` if `shouldCommit`; `killTransaction` in catch | — | Forgetting to pass `req` in a hook's nested op → runs outside tx |

Validation and authorization: field validation inside `beforeChange` walker ([fields/hooks/beforeChange](../../../packages/payload/src/fields/hooks/beforeChange)); operation access at [create.ts#L155-L157](../../../packages/payload/src/collections/operations/create.ts#L155-L157); default access = "any logged-in user" ([executeAccess.ts#L34-L36](../../../packages/payload/src/auth/executeAccess.ts#L34-L36)).

Persistence and side effects: DB write L312-317, version L334-346, local file write L278-280, email L352-362.

Tests that cover it: [test/collections-rest/int.spec.ts](../../../test/collections-rest/int.spec.ts) (REST CRUD), [test/hooks](../../../test/hooks), [test/access-control/int.spec.ts](../../../test/access-control/int.spec.ts).

What juniors usually miss: the same operation serves REST, GraphQL, and the Local API — so a "REST bug" is usually an operation bug reproducible with `payload.create()` in a Vitest suite.

What seniors notice: side effects (email, file writes) interleaved with an open transaction; the hook contract (`data = (await hook(...)) || data` at L199-207 — returning `undefined` keeps previous data, returning falsy-but-meaningful values is impossible).

Interview angle: "Walk me through what happens when a POST hits your API" — this trace, told in 90 seconds, is a complete answer with evidence.

Drill: predict the order: access check vs `beforeValidate` — which runs first? Check L155 vs L182. Self-grade — Basic: correct order after looking. Solid: you can say *why* access-before-file-generation matters (don't do work for unauthorized callers). Strong: you can name what `overrideAccess: true` skips and what it does NOT skip (validation still runs).

---

## Flow 2: Login and the JWT boundary — `POST /api/users/login`

Why this flow matters: authn (who are you) vs authz (what may you do) is the most common interview boundary question, and this file shows account lockout, timing-of-check subtleties, and cookie security in one place.

Open these files first:
- [packages/payload/src/auth/operations/login.ts#L71-L260](../../../packages/payload/src/auth/operations/login.ts#L71-L260)
- [packages/payload/src/auth/strategies/jwt.ts#L77-L133](../../../packages/payload/src/auth/strategies/jwt.ts#L77-L133)
- [packages/payload/src/auth/cookies.ts#L28-L111](../../../packages/payload/src/auth/cookies.ts#L28-L111)

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | payload | [login.ts#L113-L118](../../../packages/payload/src/auth/operations/login.ts#L113-L118) | Email/username lowercased + trimmed | strings | Normalization must match create-side ([ensureUsernameOrEmail](../../../packages/payload/src/auth/ensureUsernameOrEmail.ts)) |
| 2 | payload | [login.ts#L123-L155](../../../packages/payload/src/auth/operations/login.ts#L123-L155) | Required-field validation → `ValidationError` | — | Error shape leaks which field missing (fine) |
| 3 | payload | [login.ts#L199-L210](../../../packages/payload/src/auth/operations/login.ts#L199-L210) | Trash-filtered `db.findOne` | user doc | — |
| 4 | payload | [login.ts#L57-L69](../../../packages/payload/src/auth/operations/login.ts#L57-L69) | `checkLoginPermission`: not found or `lockUntil` in future → throw | — | Same error for "no user" and "bad password" ↓ |
| 5 | payload | [login.ts#L221-L243](../../../packages/payload/src/auth/operations/login.ts#L221-L243) | Password verify; on failure increment attempts then **re-check** lock ("in case parallel updates occurred", L234) | — | Lockout is best-effort under concurrency — read the comment at L52-56 |
| 6 | payload | [login.ts#L245-L247](../../../packages/payload/src/auth/operations/login.ts#L245-L247) | Unverified email rejected | — | — |
| 7 | payload | [login.ts#L249-L250](../../../packages/payload/src/auth/operations/login.ts#L249-L250) | Transaction starts only *after* auth succeeds | — | Attempt-increment writes happen outside tx (intentional: must persist even on failure) |
| 8 | payload | jwt sign + [sessions.ts](../../../packages/payload/src/auth/sessions.ts) | Session id added to user, JWT (`id`, `collection`, `sid`) signed with `payload.secret` | token | Secret rotation logs everyone out |
| 9 | next/payload | [cookies.ts#L28-L111](../../../packages/payload/src/auth/cookies.ts#L28-L111) | HttpOnly cookie built; `secure` forced when `SameSite=None` (L50) | Set-Cookie | Cross-domain setups need `None`+`Secure` |
| 10 | later requests | [jwt.ts#L84-L114](../../../packages/payload/src/auth/strategies/jwt.ts#L84-L114) | `extractJWT` → `jwtVerify` → `findByID` → sessions check (`sid` must exist on user, L104-114) → `req.user` | user | Catch block falls back to dev auto-login (L127-132) — config-gated, off in prod |

Validation and authorization: this flow is authentication; authorization happens per-operation later via `executeAccess`. The JWT is *stateful-ish*: `useSessions` makes revocation possible because the token's `sid` is checked against the DB user every request.

Tests that cover it: `test/auth/int.spec.ts` (upstream; stripped from this snapshot by the security filter — use [test/auth/e2e.spec.ts](../../../test/auth/e2e.spec.ts) and [test/auth/removed-token/int.spec.ts](../../../test/auth/removed-token/int.spec.ts) here) (login, lockout, refresh), [test/auth-basic](../../../test/auth-basic).

What juniors usually miss: `checkLoginPermission` throws the *same* `AuthenticationError` for unknown user and wrong password (L62-64 + L242) — deliberate username-enumeration defense.

What seniors notice: the comment at [login.ts#L52-L56](../../../packages/payload/src/auth/operations/login.ts#L52-L56) documenting an ownership contract ("whoever increments login attempts is responsible for locking"); and that lockout increments are racy by design but re-checked (L234-239) — a documented tradeoff, not a bug.

Interview angle: "How would you implement account lockout?" and "JWTs vs sessions?" — this repo's answer is a hybrid: JWT for statelessness, embedded session id for revocability.

Drill: find where the token *expires* and where a refresh happens ([packages/payload/src/auth/operations/refresh.ts](../../../packages/payload/src/auth/operations/refresh.ts)). Strong: explain why refresh needs the old token to still be valid.

---

## Flow 3: Row-level security read — `GET /api/posts?where[...]`

Why this flow matters: "access function returns a query" is Payload's sharpest idea and generalizes to every multi-tenant system you will ever build.

Open these files first:
- [packages/payload/src/collections/operations/find.ts#L118-L221](../../../packages/payload/src/collections/operations/find.ts#L118-L221)
- [packages/payload/src/database/combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22)
- [packages/payload/src/auth/executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42)

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | payload | [find.ts#L124-L142](../../../packages/payload/src/collections/operations/find.ts#L124-L142) | `executeAccess(read)`; `false` + `disableErrors` → synthetic empty page | `true`/`Where`/`false` | Returning `true` from access = whole table readable |
| 2 | payload | [find.ts#L154](../../../packages/payload/src/collections/operations/find.ts#L154) | `combineQueries(where, accessResult)` — user query AND access constraint | `{ and: [...] }` | If someone OR-ed instead, access would be optional — the 15-line file is load-bearing |
| 3 | payload | [find.ts#L155-L167](../../../packages/payload/src/collections/operations/find.ts#L155-L167) | `sanitizeWhereQuery`, trash filter, sort sanitization | `Where` | Unvalidated field paths |
| 4 | payload | [find.ts#L179-L185 / L203-L208](../../../packages/payload/src/collections/operations/find.ts#L179-L208) | `validateQueryPaths` — rejects queries on fields the user can't query; drafts branch rewrites keys to `version.*` | — | Field-level read access enforced here too |
| 5 | payload | [find.ts#L187-L221](../../../packages/payload/src/collections/operations/find.ts#L187-L221) | `payload.db.queryDrafts` or `payload.db.find`; default limit 10 (L149), joins stripped for GraphQL (L189, L213) | `PaginatedDocs` | Unbounded `limit=0` queries |
| 6 | payload | afterRead walker (below L221) | Field access + hidden-field stripping + depth population via dataloader | shaped docs | N+1 → [dataloader.ts#L13-L20](../../../packages/payload/src/collections/dataloader.ts#L13-L20) |

Validation and authorization: three distinct layers — operation access (L124), query-path validation (L179/L203), and field-level access during `afterRead`. A junior sees one gate; there are three.

Tests that cover it: [test/access-control/int.spec.ts](../../../test/access-control/int.spec.ts) — including where-constraint access; [test/collections-rest](../../../test/collections-rest) for pagination/filters.

What juniors usually miss: an access function returning a `Where` never throws a 403 on list reads — unauthorized rows just *don't appear*. Silent filtering is the desired UX and a debugging trap.

What seniors notice: the empty-page fabrication at L128-141 keeps the response shape stable (`totalDocs: 0`) so clients don't branch; and `queryDrafts` swaps the *entire target table* to versions while keeping the API contract identical.

Interview angle: "Design multi-tenant data isolation" — answer with constraint-injection at the query layer, citing `combineQueries`, versus per-row post-filtering (breaks pagination) or DB-level RLS (stronger, less portable).

Drill: write the access function that lets users read only their own posts, then predict the SQL/Mongo query for `GET /api/posts?where[title][contains]=x`. Strong: you write `{ and: [{title:{contains:'x'}}, {owner:{equals:user.id}}] }` without running it.

---

## Flow 4: Draft save and versions

Why this flow matters: versioning is the CMS's product core, and its write pattern (immutable log + retention + in-place autosave) is a classic design interview topic.

Open these files first:
- [packages/payload/src/versions/saveVersion.ts#L64-L151](../../../packages/payload/src/versions/saveVersion.ts#L64-L151)
- [packages/payload/src/collections/operations/create.ts#L125-L132](../../../packages/payload/src/collections/operations/create.ts#L125-L132) — `_status = 'draft'`
- [packages/payload/src/collections/operations/find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201) — reading drafts

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | payload | [create.ts#L125-L132](../../../packages/payload/src/collections/operations/create.ts#L125-L132) | `draft: true` + drafts enabled → `data._status='draft'`; validation may be skipped (L243) | data | Draft data can be invalid *by design* |
| 2 | payload | [saveVersion.ts#L73-L84](../../../packages/payload/src/versions/saveVersion.ts#L73-L84) | Autosave/unpublish → update latest version row in place (`shouldUpdate` checks `autosave===true`) | version row | Autosave overwrites history intentionally |
| 3 | payload | [saveVersion.ts#L86-L111](../../../packages/payload/src/versions/saveVersion.ts#L86-L111) | Otherwise insert via `db.createVersion` with `parent: id` | append-only log | — |
| 4 | payload | [saveVersion.ts#L140-L151](../../../packages/payload/src/versions/saveVersion.ts#L140-L151) | `enforceMaxVersions` retention | — | Retention deletes are extra writes per save |
| 5 | payload | [find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201) | Draft reads: query keys rewritten `title` → `version.title`, `db.queryDrafts` | versions table | Query rewriting must stay in sync with schema |

Validation and authorization: drafts skip field validation unless `validate: true` on drafts config ([create.ts#L243](../../../packages/payload/src/collections/operations/create.ts#L243) via `hasDraftValidationEnabled`); version read access via `restrictedVersions` tests.

Tests: [test/versions/int.spec.ts](../../../test/versions/int.spec.ts) (drafts, autosave, restore), [test/access-control](../../../test/access-control) `restrictedVersionsSlug`.

What juniors usually miss: published documents live in the main table *and* have a version row; the draft you edit is not the row the public API reads until publish.

What seniors notice: the invariant that the versions table's latest row must agree with the parent table after publish — every code path that writes one must write the other in the same transaction (`req` passed through at [saveVersion.ts#L96](../../../packages/payload/src/versions/saveVersion.ts#L96)).

Interview angle: "Design document version history" — cover append-only log, retention (`max`), autosave-in-place as a write-amplification optimization, and restore as "create new version from old snapshot".

Drill: in [test/versions](../../../test/versions), find the test that proves autosave doesn't grow version count. If none exists, write its description. Strong: you identify `shouldUpdate` at [saveVersion.ts#L81](../../../packages/payload/src/versions/saveVersion.ts#L81) as the behavior under test.

---

## Flow 5: Background jobs — queue, claim, run

Why this flow matters: async reliability (retries, idempotency, at-least-once vs at-most-once) is a guaranteed mid-level interview theme.

Open these files first:
- [packages/payload/src/queues/endpoints/run.ts#L11-L110](../../../packages/payload/src/queues/endpoints/run.ts#L11-L110) — the trigger
- [packages/payload/src/config/defaults.ts#L57-L61](../../../packages/payload/src/config/defaults.ts#L57-L61) — default access
- [packages/payload/src/queues/operations/runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) — the runner
- [packages/payload/src/config/sanitize.ts#L362-L406](../../../packages/payload/src/config/sanitize.ts#L362-L406) — jobs collection injected into config

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | app code | `payload.jobs.queue(...)` ([queues/localAPI.ts](../../../packages/payload/src/queues/localAPI.ts)) | Insert a doc into the `payload-jobs` collection | job doc (task/workflow, input, queue) | DB-as-queue: polling, no push |
| 2 | cron/user | [run.ts#L12-L35](../../../packages/payload/src/queues/endpoints/run.ts#L12-L35) | `GET /api/payload-jobs/run` — access = `jobsConfig.access.run`, default `defaultAccess` = any logged-in user ([defaults.ts#L57-L61](../../../packages/payload/src/config/defaults.ts#L57-L61), [defaultAccess.ts#L3](../../../packages/payload/src/auth/defaultAccess.ts#L3)) | 401 or continue | Vercel Cron sends no user → you *must* override access to check `CRON_SECRET`; GET chosen deliberately for cron compatibility (comment L6-L10) |
| 3 | payload | [run.ts#L57-L60](../../../packages/payload/src/queues/endpoints/run.ts#L57-L60) | `handleSchedules` enqueues due scheduled jobs first | — | Schedule handling coupled to run trigger |
| 4 | payload | [runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) | Query runnable jobs (limit, queue), execute sequentially/eventually | job docs | Claiming semantics: *investigate* how concurrent runners avoid double-execution before asserting anything in an interview |
| 5 | payload | [runJobs/runJob/index.ts#L30](../../../packages/payload/src/queues/operations/runJobs/runJob/index.ts#L30) | Status per run: `'error' \| 'error-reached-max-retries' \| 'success'`; task retries with backoff config | job updated | Handlers must be idempotent — at-least-once execution |
| 6 | payload | [run.ts#L78-L106](../../../packages/payload/src/queues/endpoints/run.ts#L78-L106) | Response includes `remainingJobsFromQueried` so the caller can loop | JSON | Long-running jobs vs serverless timeouts |

Validation and authorization: endpoint access above; note [run.ts#L24](../../../packages/payload/src/queues/endpoints/run.ts#L24) has a `?? (() => true)` fallback — safe only because [defaults.ts#L135-L143](../../../packages/payload/src/config/defaults.ts#L135-L143) always installs `defaultAccess`. Two files must agree — a *boundary* worth a review comment.

Tests: [test/queues/int.spec.ts](../../../test/queues/int.spec.ts) (large suite: retries, schedules, workflows).

What juniors usually miss: there is no daemon. On serverless, jobs only run when something hits the endpoint (or autorun crons in long-running deployments).

What seniors notice: jobs are rows in a normal collection (injected at [sanitize.ts#L391-L405](../../../packages/payload/src/config/sanitize.ts#L391-L405)) — you get admin UI, access control, and migrations for free, at the cost of DB polling and contention under load.

Interview angle: "Design a job queue on top of a database" — cover claiming (row locking / status flips), retries with backoff, idempotency keys, and when to graduate to SQS/BullMQ.

Drill: read [runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) and answer: what happens if the process crashes mid-job? Which field(s) would let a reaper detect the orphan? Strong answers reference the job doc's status/`processing` fields and propose a stalled-job timeout.

---

## Flow 6: File upload with external fetch — SSRF boundary

Why this flow matters: uploads are the classic "user input becomes server behavior" surface: filenames, mime types, image processing, and URL fetching.

Open these files first:
- [packages/payload/src/uploads/generateFileData.ts](../../../packages/payload/src/uploads/generateFileData.ts) — intake pipeline
- [packages/payload/src/uploads/safeFetch.ts#L14-L89](../../../packages/payload/src/uploads/safeFetch.ts#L14-L89) — SSRF defense
- [packages/payload/src/uploads/mimeTypeValidator.ts#L5-L18](../../../packages/payload/src/uploads/mimeTypeValidator.ts#L5-L18)

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | payload | [create.ts#L163-L176](../../../packages/payload/src/collections/operations/create.ts#L163-L176) | `generateFileData` — resize config, safe filename ([getSafeFilename.ts](../../../packages/payload/src/uploads/getSafeFilename.ts)), mime detection | data + file buffers | Path traversal via filename |
| 2 | payload | [getExternalFile.ts](../../../packages/payload/src/uploads/getExternalFile.ts) (paste-URL feature) | Server fetches a user-supplied URL via `safeFetch` | file bytes | SSRF — the reason safeFetch exists |
| 3 | payload | [safeFetch.ts#L35-L55](../../../packages/payload/src/uploads/safeFetch.ts#L35-L55) | DNS lookup interceptor rejects non-`unicast` ranges (private IPs, loopback) **at resolution time** — defeats DNS-rebinding-style tricks | — | L88 `redirect: 'manual'` blocks redirect-to-internal |
| 4 | payload | [mimeTypeValidator.ts#L5-L18](../../../packages/payload/src/uploads/mimeTypeValidator.ts#L5-L18) | Declared mime validated against allowlist | — | Mime comes from detection/headers; defense in depth, not proof |
| 5 | payload | [create.ts#L278-L280](../../../packages/payload/src/collections/operations/create.ts#L278-L280) | `uploadFiles` writes to disk unless `disableLocalStorage` (cloud adapters) | files on disk/cloud | Disk writes before commit; orphan files on rollback (cleanup via [unlinkTempFiles](../../../packages/payload/src/uploads/unlinkTempFiles.ts)) |
| 6 | payload | [checkFileAccess.ts](../../../packages/payload/src/uploads/checkFileAccess.ts) | Serving static files re-runs read access (`isReadingStaticFile` arg visible in [executeAccess.ts#L10](../../../packages/payload/src/auth/executeAccess.ts#L10)) | — | Files are documents; direct-URL access must honor doc access |

Tests: [test/uploads/int.spec.ts](../../../test/uploads/int.spec.ts) (huge suite), [packages/payload/src/uploads/safeFetch...](../../../packages/payload/src/uploads) has unit specs alongside (`getSafeFilename.spec.ts`, `mimeTypeValidator.spec.ts`).

What juniors usually miss: the file URL is protected by *document* access control — serving `/api/media/file/x.png` goes through `checkFileAccess`, not just static hosting.

What seniors notice: SSRF is blocked at the **socket layer** (custom undici dispatcher), not by URL string inspection — string checks lose to redirects and DNS games; this design doesn't.

Interview angle: "How do you safely fetch a user-provided URL server-side?" — allowlist > blocklist, resolve-then-verify IPs, disable redirects, timeouts. This repo is your concrete citation.

Drill: list three ways a naive `fetch(userUrl)` can reach `169.254.169.254` even with a hostname blocklist, and map each to the specific line in safeFetch that stops it. Strong: redirect (L88), DNS resolution to private IP (L35-55), raw IP/IPv6-bracket forms (L76-84).

---

## Flow 7: Admin UI form state — RSC + server function round-trip

Why this flow matters: this is the repo's most distinctive frontend pattern: form logic (validation, conditions, permissions) runs on the *server*, and the client holds a reducer of field state.

Open these files first:
- [packages/ui/src/forms/Form/index.tsx#L248-L380](../../../packages/ui/src/forms/Form/index.tsx#L248-L380) — client submit
- [packages/ui/src/utilities/buildFormState.ts#L60-L130](../../../packages/ui/src/utilities/buildFormState.ts#L60-L130) — server function
- [packages/ui/src/forms/Form/mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts) — reconciliation

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | ui (client) | [Form/index.tsx#L248](../../../packages/ui/src/forms/Form/index.tsx#L248) | `submit` callback: reduce field reducer state → values | `FormState` → data | Stale closures if deps wrong |
| 2 | ui (client) | field onChange | Debounced server-function call to rebuild form state | args incl. `formState` | Chatty network under fast typing |
| 3 | ui (server) | [buildFormState.ts#L67](../../../packages/ui/src/utilities/buildFormState.ts#L67) | `canAccessAdmin({ req })` — the server function is a public endpoint and re-authenticates | — | Server functions that skip this = vuln class |
| 4 | ui (server) | [buildFormState.ts#L131-L175](../../../packages/ui/src/utilities/buildFormState.ts#L131-L175) | Schema maps resolved from config; `data = incomingData \|\| reduceFieldsToValues(formState)` | schema-aware state | `schemaPath` must exist (throws L158) |
| 5 | ui (server) | `fieldSchemasToFormState` (L210+) | Runs conditions, validation, field permissions server-side | new `FormState` | Cost scales with field count → form-state perf suites exist ([test/field-perf](../../../test/field-perf)) |
| 6 | ui (client) | [mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts) | Server result merged into reducer without clobbering newer local keystrokes | merged state | Race between round-trips — ordering matters |
| 7 | ui (client) | save | Actual document save hits REST/server function → Flow 1 | — | Duplicate validation client/server is avoided: server is the only validator |

Validation and authorization: validation runs server-side in step 5 (single source of truth); admin gate at step 3; document save re-runs full operation access.

Tests: [test/form-state/int.spec.ts](../../../test/form-state/int.spec.ts) and e2e suites; [test/admin](../../../test/admin) e2e.

What juniors usually miss: there is no Formik/react-hook-form; field components subscribe to a context-held reducer, and "validation logic" lives in field config on the server.

What seniors notice: `checkForStaleData`/`originalUpdatedAt` args ([buildFormState.ts#L93, L105](../../../packages/ui/src/utilities/buildFormState.ts#L93-L105)) — optimistic-concurrency signals for detecting that someone else saved meanwhile, paired with the locked-documents system.

Interview angle: "Where should form validation live?" — client-only (fast, unsafe), duplicated (drifts), or server-authoritative with optimistic UI (this repo). Know the tradeoff each way.

Drill: type quickly in a text field with devtools network open (`pnpm run dev`); count form-state requests and find the debounce in [packages/ui/src/forms](../../../packages/ui/src/forms). Strong: you can explain what breaks if merge (step 6) naively replaced local state.
