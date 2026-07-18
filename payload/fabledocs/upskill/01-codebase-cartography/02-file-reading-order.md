# File Reading Order

Thirty files. Read in order; each entry says why it matters, what to look for, and what to skip. Times are honest — some of these are long files you should *skim with intent*, not read line-by-line.

## Junior path (1–12): "how does anything work?"

| # | File | Why / look for | Ignore |
| --- | --- | --- | --- |
| 1 | [test/_community/config.ts](../../../test/_community/config.ts) | The smallest real config. Note `collections`, `admin.user`, `onInit`. | — |
| 2 | [packages/payload/src/config/types.ts](../../../packages/payload/src/config/types.ts) | Skim `Config` type — the whole product is options on this object. | The 90% you don't recognize yet |
| 3 | [packages/payload/src/index.ts](../../../packages/payload/src/index.ts) | The `payload` instance: Local API methods, `db`, `config`, `logger`. Search `getPayload`. | Export lists |
| 4 | [packages/payload/src/collections/operations/create.ts](../../../packages/payload/src/collections/operations/create.ts#L64-L399) | The canonical operation. Follow the banner comments: transaction → hooks → access → files → db → versions → afterRead. | Locale-status branch L246-272 |
| 5 | [packages/payload/src/auth/executeAccess.ts](../../../packages/payload/src/auth/executeAccess.ts#L13-L42) | Entire authz kernel. Note the default at L34-36: *no access function → any logged-in user passes*. | — |
| 6 | [packages/payload/src/collections/operations/find.ts](../../../packages/payload/src/collections/operations/find.ts#L118-L221) | Access result AND-ed into the query (L154); default limit 10 (L149); drafts branch. | Lock-status block |
| 7 | [packages/payload/src/database/combineQueries.ts](../../../packages/payload/src/database/combineQueries.ts#L8-L22) | 15 lines that make row-level security possible. | — |
| 8 | [packages/next/src/routes/rest/index.ts](../../../packages/next/src/routes/rest/index.ts#L8-L61) | One catch-all handler = whole REST API. | OG-image endpoint |
| 9 | [packages/payload/src/utilities/handleEndpoints.ts](../../../packages/payload/src/utilities/handleEndpoints.ts#L63-L182) | Hand-rolled router: URL segments → collection/global → endpoint handler. Note the `X-Payload-HTTP-Method-Override` POST-as-GET trick (L85-132). | — |
| 10 | [packages/payload/src/auth/operations/login.ts](../../../packages/payload/src/auth/operations/login.ts#L71-L250) | Sanitization, lockout, attempt counting, then JWT. | Username/email matrix L169-197 on first pass |
| 11 | [packages/payload/src/auth/strategies/jwt.ts](../../../packages/payload/src/auth/strategies/jwt.ts#L77-L133) | Token → `req.user`; sessions check; dev auto-login fallback. | — |
| 12 | [test/access-control/int.spec.ts](../../../test/access-control/int.spec.ts#L1-L50) | How features are tested: `initPayloadInt(dirname)` boots a real CMS per suite. | — |

## Mid path (13–22): "is this the right pattern?"

| # | File | Why / look for |
| --- | --- | --- |
| 13 | [packages/payload/src/utilities/initTransaction.ts](../../../packages/payload/src/utilities/initTransaction.ts#L9-L35) | Request-scoped transactions; `transactionID` can be a *Promise* — read the comment at L13-17 and ask why. |
| 14 | [packages/drizzle/src/transactions/beginTransaction.ts](../../../packages/drizzle/src/transactions/beginTransaction.ts#L27-L64) | The "lifted resolve/reject" trick that turns Drizzle's callback transactions into begin/commit/rollback. Interview gold. |
| 15 | [packages/payload/src/collections/dataloader.ts](../../../packages/payload/src/collections/dataloader.ts#L13-L133) | N+1 defense: batch by find-args; sequential execution "so as to not hang transactions" (L91). |
| 16 | [packages/payload/src/fields/hooks/beforeChange/index.ts](../../../packages/payload/src/fields/hooks/beforeChange/index.ts) | The field-tree walker: validation + field hooks + field access run per field. Skim the traversal shape. |
| 17 | [packages/payload/src/versions/saveVersion.ts](../../../packages/payload/src/versions/saveVersion.ts#L64-L151) | Autosave updates latest version in place; else insert; `enforceMaxVersions` retention. |
| 18 | [packages/payload/src/queues/endpoints/run.ts](../../../packages/payload/src/queues/endpoints/run.ts#L11-L69) | Jobs run via GET (Vercel Cron); access default is "any logged-in user" from [config/defaults.ts#L57-L61](../../../packages/payload/src/config/defaults.ts#L57-L61). |
| 19 | [packages/payload/src/uploads/safeFetch.ts](../../../packages/payload/src/uploads/safeFetch.ts#L14-L89) | Real SSRF defense: IP-range check *at DNS lookup time*, `redirect: 'manual'`. |
| 20 | [packages/ui/src/utilities/buildFormState.ts](../../../packages/ui/src/utilities/buildFormState.ts#L60-L130) | The admin panel's core server function; `canAccessAdmin` guard at L67. |
| 21 | [packages/ui/src/forms/Form/index.tsx](../../../packages/ui/src/forms/Form/index.tsx#L248-L380) | Client form submit: reducer-held field state, server round-trips. |
| 22 | [packages/payload/src/config/sanitize.ts](../../../packages/payload/src/config/sanitize.ts#L350-L428) | Config is *compiled*: system collections (jobs, locked-documents, preferences) are injected here. |

## Senior path (23–30): "what does this commit us to?"

| # | File | Why |
| --- | --- | --- |
| 23 | [packages/payload/src/database/types.ts](../../../packages/payload/src/database/types.ts) | The adapter contract — the repo's biggest commitment. Count the methods; each is a promise to every adapter author. |
| 24 | [packages/drizzle/src/schema (dir)](../../../packages/drizzle/src/schema) | Config → SQL tables: arrays/blocks become relational tables; localization becomes `_locales` tables. |
| 25 | [packages/payload/src/queues/operations/runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) | Job claiming, sequencing, failure accounting. Ask: what stops two workers double-running a job? (Investigate.) |
| 26 | [packages/payload/src/collections/operations/updateByID.ts](../../../packages/payload/src/collections/operations/updateByID.ts) | Compare with create; where draft/publish/locale forks add complexity. |
| 27 | [packages/graphql/src/index.ts](../../../packages/graphql/src/index.ts) | Schema generated from config; resolvers reuse operations. |
| 28 | [packages/payload/src/uploads/generateFileData.ts](../../../packages/payload/src/uploads/generateFileData.ts) | File intake: sizes, mime detection, safe filenames. |
| 29 | [packages/next/src/withPayload (dir)](../../../packages/next/src/withPayload) | How Payload rides Next's build without forking it. |
| 30 | [packages/payload/src/utilities/handleEndpoints.ts#L96-L108](../../../packages/payload/src/utilities/handleEndpoints.ts#L96-L108) | Re-read closely. `fallbackLocale=${data.depth}` at L106 and the `&` with no `?` when only `fallbackLocale` is present — *possible defect*; see [09-reference/risk-register.md](../09-reference/risk-register.md). Seniors find these by reading slowly. |

## Drill

After files 1–12, close everything and write the request lifecycle of `POST /api/posts` from memory as a numbered list with file names. **Self-grade** — Basic: 4 steps naming route → operation → db. Solid: hooks and access in the right order, transaction start/commit placed correctly. Strong: you note where the version row is written and where a failure rolls everything back ([killTransaction](../../../packages/payload/src/utilities/killTransaction.ts) in the catch).
