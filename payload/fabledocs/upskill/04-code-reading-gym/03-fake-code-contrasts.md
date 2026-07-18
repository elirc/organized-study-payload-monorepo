# Fake-Code Contrasts

Ten bad-vs-better pairs. Every snippet is **fake** (labeled), but each "better" shape mirrors a real pattern in this repo (anchored). Read the bad one first and name the problem *before* reading on.

---

## 1. The `overrideAccess` leak

```ts
// Illustrative fake code: not from this repo
// app/api/my-dashboard/route.ts
export const GET = async (req) => {
  const payload = await getPayload({ config })
  const orders = await payload.find({ collection: 'orders' }) // ← runs as god
  return Response.json(orders)
}
```

```ts
// Illustrative fake code: not from this repo
const { user } = await payload.auth({ headers: req.headers })
const orders = await payload.find({
  collection: 'orders',
  overrideAccess: false,   // enforce access functions
  user,                    // as this user
})
```

Real pattern: the repo's own rule in [CLAUDE.md](../../../CLAUDE.md) ("Building server functions… Always use `overrideAccess: false`"); enforcement point [create.ts#L155-L157](../../../packages/payload/src/collections/operations/create.ts#L155-L157). Novice instinct exposed: "the Local API is just a convenient ORM." It isn't — it's a *privileged* API.

## 2. Post-filtering instead of query constraints

```ts
// Illustrative fake code: not from this repo
const all = await db.find('posts', {})              // fetch everything
const mine = all.filter(p => p.owner === user.id)   // filter in JS
return paginate(mine, page)                          // pagination is now a lie
```

```ts
// Illustrative fake code: not from this repo
const constraint = { owner: { equals: user.id } }    // access as data
const result = await db.find('posts', { and: [userWhere, constraint] }, { page })
```

Real pattern: [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22). The bad version breaks `totalDocs`, leaks counts, and dies at scale.

## 3. Nested write that escapes the transaction

```ts
// Illustrative fake code: not from this repo
hooks: { afterChange: [async ({ doc }) => {
  await payload.update({ collection: 'stats', id: 1, data: { count: doc.count } })
  // ← no req: separate transaction; survives rollback of the parent write
}]}
```

```ts
// Illustrative fake code: not from this repo
hooks: { afterChange: [async ({ doc, req }) => {
  await payload.update({ collection: 'stats', id: 1, data: {...}, req }) // same tx
}]}
```

Real pattern: `req` carried into every db call ([create.ts#L312-L316](../../../packages/payload/src/collections/operations/create.ts#L312-L316); design in [initTransaction.ts](../../../packages/payload/src/utilities/initTransaction.ts)).

## 4. Coupling UI shape to DB shape

```ts
// Illustrative fake code: not from this repo
// component fetches raw rows and renders DB column names
const rows = await sql`SELECT * FROM posts_locales WHERE ...`
return rows.map(r => <td>{r._parent_id}</td>)
```

Better: the UI consumes *operation output* (afterRead-shaped docs with locales resolved — [create.ts#L368-L382](../../../packages/payload/src/collections/operations/create.ts#L368-L382)); storage details (`_locales` tables, `_parent_id`) stay inside the adapter ([packages/drizzle/src/schema](../../../packages/drizzle/src/schema)). Renaming a column shouldn't reach a React component.

## 5. Swallowed errors that change meaning

```ts
// Illustrative fake code: not from this repo
try {
  const user = await verifyAndLoadUser(token)
  return user
} catch { return null }   // DB down? bad token? same thing now.
```

Better: catch *narrowly* or translate at the boundary with the cause preserved — see how [safeFetch.ts#L90-L108](../../../packages/payload/src/uploads/safeFetch.ts#L90-L108) unwraps `error.cause` to keep the real message, vs the deliberate-but-worth-knowing broad catch in [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132). If you copy the broad catch, be able to say *why* it's safe here (auth default = anonymous) and where it wouldn't be.

## 6. N+1 population

```ts
// Illustrative fake code: not from this repo
for (const post of posts) {
  post.author = await payload.findByID({ collection: 'users', id: post.author })
}
```

Better: batch by args and issue one `in` query — exactly [dataloader.ts#L49-L133](../../../packages/payload/src/collections/dataloader.ts#L49-L133), whose batch key includes locale/depth/access so privilege contexts never share a batch.

## 7. Boolean query params, trusted

```ts
// Illustrative fake code: not from this repo
if (req.query.allQueues) runEverything()   // "false" is truthy!
```

Better: explicit string comparison — the repo does `allQueues && !(allQueues === 'false')` ([run.ts#L55](../../../packages/payload/src/queues/endpoints/run.ts#L55)) and `Number(limit)` + `isNaN` (L71-73). HTTP gives you strings; parse, don't assume.

## 8. Autosave that destroys manual saves

```ts
// Illustrative fake code: not from this repo
async function autosave(doc) {
  await versions.updateLatest(doc.id, doc)   // clobbers whatever is latest
}
```

Better: only overwrite the latest version *if it was itself an autosave* — the `shouldUpdate: (v) => v.autosave === true` predicate at [saveVersion.ts#L81](../../../packages/payload/src/versions/saveVersion.ts#L81). One predicate = the line between autosave and data loss.

## 9. SSRF "protection" by string inspection

```ts
// Illustrative fake code: not from this repo
if (url.includes('localhost') || url.includes('127.0.0.1')) throw new Error('blocked')
await fetch(url)   // http://internal.evil.com → 302 → http://169.254.169.254 ✔ passes
```

Better: validate the **resolved IP** inside the agent's DNS lookup and refuse redirects — [safeFetch.ts#L35-L59, L88](../../../packages/payload/src/uploads/safeFetch.ts#L35-L59). Representation games (decimal IPs, IPv6 brackets, DNS rebinding) never reach the check.

## 10. Casual public-contract change

```ts
// Illustrative fake code: not from this repo
// "cleanup": change access functions to return only booleans
export type Access = (args) => boolean | Promise<boolean>   // was boolean | Where
```

Better: `boolean | Where` is a **public contract** ([executeAccess.ts#L16](../../../packages/payload/src/auth/executeAccess.ts#L16)) consumed by combineQueries, permission evaluation, and every user's config. Narrowing it is semver-major and kills row-level security. Before "simplifying" a type, find its consumers; contracts are edited with migration plans, not refactors. (Repo convention supporting evolution: object params everywhere — [CLAUDE.md](../../../CLAUDE.md).)

---

**Drill**: for contrasts 1, 3, and 8, write the *test* that would catch the bad version (one sentence each). Strong answers name the fixture state and the assertion, e.g. #8: "create manual version, run autosave, expect version count +1 and manual snapshot intact."
