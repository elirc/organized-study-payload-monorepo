# Systematic Debugging

## The method

**Reproduce → narrow → hypothesize → test cheaply → fix the root cause → add regression coverage.** The repo is unusually debugging-friendly: any bug reproducible in a config can become a `test/<suite>` fixture, which is simultaneously your repro, your fix-verification, and your regression test.

Tools of this codebase: `pnpm run dev <suite>` + the admin UI; `payload.logger` (pino) output; Node inspector (`node --inspect` via the dev script); DB inspection (`payload.db.drizzle` exposes the raw client; Mongo via mongoose models); Playwright traces for e2e; the REST client in tests for HTTP-level probes. Query logging on Postgres: enable in the adapter options or watch the Docker container logs.

Below: five realistic scenarios. Practice the narration — each ends with an "interview version".

---

## Scenario 1: "Users report seeing documents that should be private"

Reproduction: `GET /api/notes` as user B returns user A's notes.
First question: is the bug in the **access function** (returns wrong constraint) or in a **bypass** (constraint never applied)?
Narrowing path:
1. Call `payload.find({ collection: 'notes', overrideAccess: false, user: userB })` in a scratch int test. Leaks? → engine/config problem. Clean? → some *other* call site bypasses.
2. If clean: grep the app for `payload.find(` calls serving that route; check each for missing `overrideAccess: false` (the [CLAUDE.md](../../../CLAUDE.md) foot-gun).
3. If leaking: log the access function's return; verify it reaches [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22) as a `Where` (a common config bug: returning `true` when meaning "constrained").
Useful probes: temporary log inside the access function; the final `fullWhere` before [find.ts#L210](../../../packages/payload/src/collections/operations/find.ts#L210).
Likely root causes: custom endpoint with default `overrideAccess`; access function returning `true` for a role it shouldn't; field-level leak via populated relationship (depth!).
Regression test: recipe 4 in [02-writing-tests-here.md](02-writing-tests-here.md) with `totalDocs` assertion.
Senior lesson: authorization bugs are almost never in the kernel; they're at call sites that *opted out*. Audit the opt-outs.
Interview version: narrate the two-branch split (engine vs call-site) first — interviewers grade the *search structure*, not the answer.

## Scenario 2: "Draft saves sometimes vanish after publishing"

Reproduction: edit draft → colleague publishes → your next autosave "disappears".
First question: data loss (row gone) or *visibility* (you're reading the published doc, draft row exists)?
Narrowing path:
1. Query versions directly: `payload.findVersions({ where: { parent: { equals: id } } })` — is the draft row there?
2. If there: read path — is the UI querying with `draft: true`? ([find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201) branch).
3. If gone: write path — did autosave *update* a row it shouldn't? Check the `shouldUpdate` predicate ([saveVersion.ts#L81](../../../packages/payload/src/versions/saveVersion.ts#L81)) and `enforceMaxVersions` retention (L140-151) — a low `max` plus frequent saves deletes history.
Useful probes: count version rows before/after each step; log `autosave` flag arriving at saveVersion.
Likely root causes: retention (`versions.max`) too small; UI reading published instead of draft; concurrent editing without checking locked-documents.
Regression test: recipe 7; plus one asserting count stable across `max` boundary.
Senior lesson: "disappeared data" bugs split into write-side and read-side; always establish *which* with a direct storage query before touching code.
Interview version: lead with "first I'd check whether the row exists — that halves the search space."

## Scenario 3: "Jobs run twice in production, emails duplicated"

Reproduction: two Vercel cron invocations overlap; the same job's task executes twice.
First question: duplicate *enqueue* or duplicate *execution*?
Narrowing path:
1. Inspect the `payload-jobs` collection: one job doc or two? Two → enqueue-side (schedule handling — [handleSchedules](../../../packages/payload/src/queues/operations/handleSchedules)); one → execution-side claiming.
2. Execution-side: read the runnable-jobs query in [runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) — what marks a job as being processed, and is that mark set atomically with the claim? (*investigate*; don't assume either way.)
3. Reproduce locally: fire two `payload.jobs.run()` concurrently in an int test against Postgres; count task executions.
Useful probes: task handler increments a counter collection; DB-level logging.
Likely root causes: non-atomic claim (SELECT then UPDATE); overlapping cron cadence vs job duration; missing idempotency key in the *handler*.
Regression test: the concurrent-runner int test; assert executions === 1 (or document at-least-once and fix the handler).
Senior lesson: with at-least-once queues, dedupe in the handler is not optional. Fix both layers or state the contract loudly.
Interview version: name the delivery-semantics vocabulary (at-least-once, idempotency key, claim atomicity) while walking the narrowing.

## Scenario 4: "Login intermittently fails right after deploy"

Reproduction: ~1 minute of `AuthenticationError` after each deploy, then self-heals.
First question: token-side (verification failing) or user-side (lookup failing)?
Narrowing path:
1. Correlate: do failures coincide with new pods? Check what invalidates tokens: `payload.secret` signs JWTs ([jwt.ts#L93-L94](../../../packages/payload/src/auth/strategies/jwt.ts#L93-L94)). A *changed/rotated* `PAYLOAD_SECRET` (e.g. per-deploy generated) invalidates every session.
2. Confirm cheaply: decode a failing cookie's JWT locally; verify against old vs new secret.
3. If secret is stable: check the broad catch at [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132) — DB connection errors during `findByID` also land there and read as "logged out". Watch DB connection logs during deploy window.
Likely root causes: env drift per environment/pod; DB cold-start window converted to silent anonymous by the catch-all.
Regression/monitoring: alert on login-failure *rate*; log (at debug) the reason class before the catch swallows it.
Senior lesson: broad catches at auth boundaries turn infrastructure incidents into "users randomly logged out" mysteries. Preserve failure classes even when returning the same result.
Interview version: this is a story about *observability of swallowed errors* — say that sentence.

## Scenario 5: "Admin edit view is slow on one collection (8s to open)"

Reproduction: `/admin/collections/products/123` — slow; other collections fine.
First question: server render (form state build) or client?
Narrowing path:
1. Devtools network: is the initial RSC/HTML slow, or hydration/afterload requests? Server-side → step 2; client → React profiler.
2. Server: the edit view builds form state for *every field* ([buildFormState.ts#L210+](../../../packages/ui/src/utilities/buildFormState.ts#L210)); products has 400 fields in nested blocks → field-count cost. Also `depth`-driven population: relationships load via dataloader — batched ([dataloader.ts#L91-L133](../../../packages/payload/src/collections/dataloader.ts#L91-L133)) but a big tree still fans out.
3. Measure, don't guess: wrap timings around form-state build (perf suites exist: [test/field-perf](../../../test/field-perf)); check DB for missing indexes on the relationship lookups; check `payload.db` query counts.
Likely root causes: enormous field trees; expensive custom field components; hooks doing per-field queries (N+1 written by *you*, defeating the loader by not sharing `req`).
Regression: a perf budget test in field-perf style.
Senior lesson: in schema-driven UIs, *schema size is a performance input*. Perf work starts with "what's the field count and depth" before profiling code.
Interview version: structure as server-vs-client split, then measure-first — the interviewer's checkbox list verbatim.

---

**Drill**: pick Scenario 3 and actually run step 3's experiment in a scratch suite (copy [test/queues](../../../test/queues) config). Whatever you find, write it up as an issue per [07-.../03-maintainer-communication.md](../07-career-and-collaboration/03-maintainer-communication.md) — even "claiming is safe, here's the proof" is a valuable doc.
