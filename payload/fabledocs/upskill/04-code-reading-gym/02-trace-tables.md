# Trace Tables

Fill in every cell yourself before checking the reference rows. Columns: **Step | File:lines | Value/shape at this point | Owner (layer) | Transformation | Risk**.

---

## Trace 1 (UI → API): Admin user edits a text field and saves

Start state: user typing in a Text field of an existing post.

| Step | File | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [packages/ui/src/forms/Form/index.tsx#L248](../../../packages/ui/src/forms/Form/index.tsx#L248) | reducer `FormState` `{path: {value, valid,...}}` | ui/client | dispatch UPDATE on keystroke | stale closure in callbacks |
| 2 | [buildFormState.ts#L60-L86](../../../packages/ui/src/utilities/buildFormState.ts#L60-L86) | args `{formState, collectionSlug, id...}` | ui/server fn | `canAccessAdmin` gate → rebuild state | unauthenticated call = 401 path |
| 3 | [buildFormState.ts#L175](../../../packages/ui/src/utilities/buildFormState.ts#L175) | `data = reduceFieldsToValues(formState)` | ui/server | state → plain doc data | lossy if state incomplete |
| 4 | [mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts) | merged FormState | ui/client | server result ⊕ newer local keystrokes | race between round-trips |
| 5 | save → REST PATCH → [updateByID.ts](../../../packages/payload/src/collections/operations/updateByID.ts) | doc data | operations | full operation pipeline (Flow 1 shape) | all of Flow 1's risks |

Your task: add rows 5a-5e expanding the update operation (access → hooks → db.updateOne → saveVersion → afterRead) with real line anchors from [updateByID.ts](../../../packages/payload/src/collections/operations/updateByID.ts).

## Trace 2 (persistence): `payload.create` for an upload collection on Postgres

| Step | File | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [create.ts#L73](../../../packages/payload/src/collections/operations/create.ts#L73) | `req.transactionID: Promise→uuid` | operations | begin tx | none if adapter lacks tx (silent) |
| 2 | [create.ts#L163-L176](../../../packages/payload/src/collections/operations/create.ts#L163-L176) | `{data, files[]}` (buffers, sizes) | uploads | file → sized variants + metadata fields | mime/side-channel |
| 3 | [create.ts#L233-L244](../../../packages/payload/src/collections/operations/create.ts#L233-L244) | `dataWithLocales` | field walkers | validation + field hooks + locale nesting | draft skips validation (L243) |
| 4 | [create.ts#L278-L280](../../../packages/payload/src/collections/operations/create.ts#L278-L280) | files on disk | uploads | buffer → fs write | disk write not rolled back by tx |
| 5 | [create.ts#L312-L317](../../../packages/payload/src/collections/operations/create.ts#L312-L317) → [drizzle/src/create.ts](../../../packages/drizzle/src/create.ts) | row(s): main + arrays/locales child tables | adapter | doc JSON → relational insert graph | partial insert without tx |
| 6 | [create.ts#L334-L346](../../../packages/payload/src/collections/operations/create.ts#L334-L346) | version row (`parent`, snapshot) | versions | copy of doc | version/parent divergence |
| 7 | commit | — | operations | resolve lifted promise ([beginTransaction.ts#L60-L64](../../../packages/drizzle/src/transactions/beginTransaction.ts#L60-L64)) | orphaned session if never called |

Your task: fill the same table for **MongoDB** and mark which rows change (child tables disappear; tx needs replica set).

## Trace 3 (auth): request with a cookie hits `GET /api/posts/:id`

| Step | File | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [handleEndpoints.ts#L135-L140](../../../packages/payload/src/utilities/handleEndpoints.ts#L135-L140) | `Request` → `PayloadRequest` | transport | run auth strategies | — |
| 2 | [extractJWT.ts](../../../packages/payload/src/auth/extractJWT.ts) | cookie/header → token string | auth | parse | multiple token sources; precedence |
| 3 | [jwt.ts#L93-L101](../../../packages/payload/src/auth/strategies/jwt.ts#L93-L101) | token → `{id, collection, sid}` → fresh user doc | auth | verify + DB load | expired → catch → anonymous |
| 4 | [jwt.ts#L104-L114](../../../packages/payload/src/auth/strategies/jwt.ts#L104-L114) | user + `_sid` | auth | session existence check | revoked session → null user |
| 5 | [findByID.ts](../../../packages/payload/src/collections/operations/findByID.ts) access | `boolean \| Where` | operations | executeAccess(read) | `Where` on a *single doc* becomes an id-AND-constraint fetch |
| 6 | afterRead walker | shaped doc | field layer | hidden fields stripped, depth populated via dataloader | over-population cost |

Your task: verify row 5 — open [findByID.ts](../../../packages/payload/src/collections/operations/findByID.ts) and record how a `Where`-type access result is applied to a by-ID read (which helper merges id + constraint?). Add file:line.

## Trace 4 (error path): beforeChange hook throws during REST create

| Step | File | What happens | Risk |
| --- | --- | --- | --- |
| 1 | [create.ts#L215-L227](../../../packages/payload/src/collections/operations/create.ts#L215-L227) | hook throws | — |
| 2 | operation catch (end of create.ts) | [killTransaction](../../../packages/payload/src/utilities/killTransaction.ts) rolls back | files already on disk (L278) are NOT rolled back |
| 3 | [routeError.ts](../../../packages/payload/src/utilities/routeError.ts) | typed error → status/message JSON | leaking internals if error isn't typed |
| 4 | client | error surface in form UI | generic 500 vs field-level errors UX |

Your task: fill in what happens with the **verification email** if the hook throws — did it send? Order matters: hooks (L215) run *before* email (L352), so no. Now answer for a failure in `saveVersion` (L334) — email hasn't sent yet either (L352 comes after). What *can* fail after the email sends? (Only afterRead/afterChange/commit — enumerate.)

## Trace 5 (background): scheduled job from due-time to done

| Step | File | What happens | Risk |
| --- | --- | --- | --- |
| 1 | external cron | `GET /api/payload-jobs/run` w/ auth satisfying `jobs.access.run` | misconfigured cron = 401 forever, silent |
| 2 | [run.ts#L57-L60](../../../packages/payload/src/queues/endpoints/run.ts#L57-L60) | `handleSchedules` enqueues due jobs | clock skew, missed windows |
| 3 | [runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) | query runnable jobs (queue, limit) | claiming under concurrency (*investigate*) |
| 4 | [runJob/index.ts](../../../packages/payload/src/queues/operations/runJobs/runJob/index.ts) | execute task(s), track status | non-idempotent handlers |
| 5 | job doc updated | `success` / `error` / `error-reached-max-retries` (L30) | retry storm on systemic failure |
| 6 | [run.ts#L99-L106](../../../packages/payload/src/queues/endpoints/run.ts#L99-L106) | response with `remainingJobsFromQueried` | caller must loop or jobs lag |

Your task: read [runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) and replace row 3 with 2-3 precise rows (the query's `where`, any status flip before execution, and file:line anchors).

---

**Self-grade across all traces** — Basic: your rows match the reference. Solid: your added rows carry real line anchors and correct value shapes. Strong: each risk cell names a *test* that would catch it, and you can narrate any one trace aloud in 90 seconds ([interview simulation](../08-interview-prep/05-debugging-and-code-review-rounds.md)).
