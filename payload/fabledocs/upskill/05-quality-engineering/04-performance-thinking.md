# Performance Thinking

**Measure first.** Every claim below is a *place to look*, not a verdict. The repo takes perf seriously enough to ship dedicated suites — [test/field-perf](../../../test/field-perf), [test/benchmark-blocks](../../../test/benchmark-blocks), [test/loader](../../../test/loader) — and a bundle-analysis script (`build:app:analyze`, [package.json](../../../package.json)).

## Performance domains in this repo

| Domain | Likely hotspot | Anchor | How to find it |
| --- | --- | --- | --- |
| DB: N+1 | Relationship population at depth | Solved by [dataloader.ts#L13-L20](../../../packages/payload/src/collections/dataloader.ts#L13-L20); *defeated* by hooks doing per-doc finds without `req` | Count queries per request (Postgres `log_statement=all` in Docker; mongoose debug) |
| DB: unbounded reads | `limit: 0` / `pagination: false` paths | default limit 10 at [find.ts#L148-L150](../../../packages/payload/src/collections/operations/find.ts#L148-L150) | grep app code for `limit: 0`; slow-query log |
| DB: missing indexes | filters/sorts on unindexed fields; access-constraint fields (`owner`) are *always* in the where — index them | field `index` option; drizzle index gen in [packages/drizzle/src/schema](../../../packages/drizzle/src/schema) | `EXPLAIN ANALYZE` the generated query |
| DB: write amplification | arrays/blocks = child-table rewrites; versions add a row per save; retention deletes | [saveVersion.ts#L86-L151](../../../packages/payload/src/versions/saveVersion.ts#L86-L151) | count statements per save |
| Server: form state | rebuilds scale with field count; runs on keystroke (debounced) | [buildFormState.ts#L210+](../../../packages/ui/src/utilities/buildFormState.ts#L210) | time the server function; field-perf suite |
| Server: transaction window | network I/O inside open tx (email [create.ts#L352](../../../packages/payload/src/collections/operations/create.ts#L352-L362), uploads) | — | pool wait metrics under load |
| Render | huge field trees, unmemoized custom components; repo rule on hook-arg memoization ([CLAUDE.md](../../../CLAUDE.md)) | React profiler on the edit view | — |
| Bundle | admin panel client JS; `export *` bans exist partly for tree-shaking | `pnpm run build:app:analyze` (**inferred**) | analyzer output |
| Serial async | awaits in loops that *don't* share a tx | contrast [dataloader.ts#L91-L93](../../../packages/payload/src/collections/dataloader.ts#L91-L93) (justified) | flame charts / clinic.js |
| Memory | large upload buffers; image resizing ([image-resizing](../../../packages/payload/src/uploads/image-resizing)) | — | heap snapshots under load |

## The senior workflow

1. **Get a number**: request duration, query count, bytes. One number beats ten intuitions.
2. **Attribute it**: server vs DB vs client vs network (Scenario 5 in [03-systematic-debugging.md](03-systematic-debugging.md) shows the split).
3. **Fix the *category***, not the instance: an N+1 fixed by adding one cache is a recurring bug; an N+1 fixed by routing through the dataloader (or adding the missing `req`) is a pattern fix.
4. **Pin it**: add a budget/regression test (field-perf style) so it can't quietly return.

## Repo-specific rules of thumb

- Depth is a multiplier: `depth: 2` on a doc with 10 relationships each pointing at docs with 10 more = fan-out. Prefer `select`/`populate` narrowing (select projections are typed! [03-type-system](../02-stack-and-language-mastery/03-type-system-and-contracts.md)).
- The access constraint is part of every query — a slow access `Where` (e.g. `contains` on unindexed text) taxes *every* list view for that user class.
- On SQL, an innocent `array` field is a join; 6 array fields on a list view = 6 joins or follow-up queries. Schema design *is* query design.

## Drill

Take a collection with a relationship + an array field. Using Postgres locally (`pnpm run dev:postgres` + statement logging), record: how many SQL statements for (a) create, (b) findByID at depth 0, (c) findByID at depth 1, (d) list of 10 at depth 1. Self-grade — Basic: you got numbers. Solid: you can explain each statement's purpose (main, child tables, versions, dataloader batch). Strong: you predict the counts *before* measuring and are within ±2, and you identify which single index would help the list most.

## Interview angle

"How would you find and fix a slow endpoint?" → the four-step workflow with the depth-multiplier example. "What's N+1 and how do you prevent it structurally?" → dataloader with privilege-aware batch keys ([pattern 8](../03-architecture-and-patterns/05-pattern-catalog.md)). → [08-interview-prep/03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q13-Q14.
