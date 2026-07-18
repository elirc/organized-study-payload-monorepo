# Writing Tests Here — Seven Recipes

All recipes use the repo's actual helpers: `initPayloadInt` boots a suite's config against a real DB; `NextRESTClient` exercises HTTP ([test/__helpers/shared](../../../test/__helpers/shared)); pattern reference: [test/access-control/int.spec.ts#L1-L50](../../../test/access-control/int.spec.ts#L1-L50). Commands are **inferred** from CLAUDE.md/package.json.

Run one suite: `pnpm run test:int access-control` · other DBs: `pnpm run test:int:postgres access-control`.

Skeleton every recipe shares:

```ts
// Illustrative fake code: not from this repo (mirrors test/access-control/int.spec.ts#L36-L50)
let payload: Payload
let restClient: NextRESTClient
beforeAll(async () => {
  ;({ payload, restClient } = await initPayloadInt(dirname))
})
```

## 1. Happy path (Local API)

```ts
// Illustrative fake code: not from this repo
it('should create a post', async () => {
  const post = await payload.create({ collection: postsSlug, data: { title: 'hi' } })
  createdIDs.push(post.id)                       // repo rule: clean up (afterEach deletes)
  expect(post.title).toBe('hi')
})
```

## 2. Validation failure

```ts
// Illustrative fake code: not from this repo
it('should reject a post without required title', async () => {
  await expect(
    payload.create({ collection: postsSlug, data: {} }),
  ).rejects.toThrow('The following field is invalid')   // ValidationError from the beforeChange walker
})
```
Behavior under test lives in the field walker invoked at [create.ts#L233-L244](../../../packages/payload/src/collections/operations/create.ts#L233-L244).

## 3. Permission failure (the one juniors write wrong)

```ts
// Illustrative fake code: not from this repo
it('should forbid create for anonymous users', async () => {
  await expect(
    payload.create({
      collection: restrictedSlug,
      data: { title: 'x' },
      overrideAccess: false,      // ← without this the test always passes
      user: null,
    }),
  ).rejects.toThrow(Forbidden)
})
```
`Forbidden` is importable from `payload` (see [int.spec.ts#L11](../../../test/access-control/int.spec.ts#L11)). Anchor: [executeAccess.ts#L25-L29](../../../packages/payload/src/auth/executeAccess.ts#L25-L29).

## 4. Cross-tenant rejection (row-level)

```ts
// Illustrative fake code: not from this repo
it('should hide other users docs from list reads', async () => {
  const mine = await payload.create({ collection: notesSlug, data: {...}, user: userA, overrideAccess: false })
  await payload.create({ collection: notesSlug, data: {...}, user: userB })   // fixture: fast path OK
  const res = await payload.find({ collection: notesSlug, overrideAccess: false, user: userA })
  expect(res.docs.map(d => d.id)).toEqual([mine.id])
  expect(res.totalDocs).toBe(1)          // pagination must not leak counts
})
```
Pins [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22) behavior. The `totalDocs` assertion is the senior touch.

## 5. REST-boundary test (headers, cookies, status codes)

```ts
// Illustrative fake code: not from this repo
it('should return 403 for restricted doc via REST', async () => {
  const response = await restClient.GET(`/${fullyRestrictedSlug}/${restricted.id}`)
  expect(response.status).toBe(403)
})
```
Use REST tests when the behavior *is* transport (status codes, cookie flags, method override). Otherwise prefer Local API — faster, same operations ([pattern 5](../03-architecture-and-patterns/05-pattern-catalog.md)).

## 6. Async side effect (queued job)

```ts
// Illustrative fake code: not from this repo
it('should run the queued task and record success', async () => {
  const job = await payload.jobs.queue({ task: 'sendReport', input: { to: 'a@b.c' } })
  await payload.jobs.run()                       // trigger the runner in-process
  const updated = await payload.findByID({ collection: 'payload-jobs', id: job.id })
  expect(updated.hasError).toBeFalsy()
})
```
Real examples throughout [test/queues/int.spec.ts](../../../test/queues/int.spec.ts) — copy its assertion style; also test the *retry* path (make the handler throw once, assert attempt count).

## 7. Versions/drafts behavior

```ts
// Illustrative fake code: not from this repo
it('should not clobber a manual save with autosave', async () => {
  await payload.update({ collection: postsSlug, id, data: { title: 'manual' }, draft: true })
  await payload.update({ collection: postsSlug, id, data: { title: 'auto' }, draft: true, autosave: true })
  const versions = await payload.findVersions({ collection: postsSlug, where: { parent: { equals: id } } })
  expect(versions.totalDocs).toBe(startingCount + 2)   // autosave appended, didn't overwrite the manual one
})
```
Pins the `shouldUpdate` predicate at [saveVersion.ts#L81](../../../packages/payload/src/versions/saveVersion.ts#L81). Compare with real suites in [test/versions](../../../test/versions).

---

## Migration-behavior note

Schema changes on SQL need migration coverage in adapter suites ([packages/drizzle/src/migrate*.ts](../../../packages/drizzle/src), [test/database](../../../test/database)); at the app level, prefer asserting *behavior after config change* (field appears, old data reads back) over asserting DDL.

**Drill**: pick recipe 4 and extend it with an *update* attempt by userB on userA's doc via REST (expect 403 or not-found — check which the repo returns and why the difference matters for enumeration). Strong: you cite the `disableErrors`/`Where`-miss distinction from [executeAccess.ts](../../../packages/payload/src/auth/executeAccess.ts).
