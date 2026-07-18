# Data Model & Persistence

## The core idea: config compiles to schema

You never write a migration to add a field — you edit a `CollectionConfig` and the adapter derives storage:

- **MongoDB** ([packages/db-mongodb](../../../packages/db-mongodb)): schemaless-ish; fields map to document keys via Mongoose models.
- **SQL** ([packages/drizzle/src/schema](../../../packages/drizzle/src/schema)): each collection → table; **array/blocks fields → child tables** with ordering columns; **localized fields → `_locales` tables**; relationships → join/relationship tables; versions → `_v` shadow tables.

Consequence: a "simple" field type choice is a *schema design decision*. An `array` field on Postgres is a one-to-many table with cascading writes — that's why array reordering, row IDs, and `_order` semantics show up in test suites ([test/array-update](../../../test/array-update), [test/fields](../../../test/fields)).

## Key entities (system collections included)

| Entity | Where defined | Notes |
| --- | --- | --- |
| Your collections | user config | main tables |
| `_versions` per collection | [versions/buildCollectionFields.ts](../../../packages/payload/src/versions/buildCollectionFields.ts) | append-ish log; `parent` FK, `autosave`, `publishedLocale` ([saveVersion.ts#L89-L101](../../../packages/payload/src/versions/saveVersion.ts#L89-L101)) |
| `payload-jobs` | injected at [config/sanitize.ts#L391-L405](../../../packages/payload/src/config/sanitize.ts#L391-L405) | queue-as-collection |
| `payload-locked-documents` | [locked-documents](../../../packages/payload/src/locked-documents), injected at [sanitize.ts#L408-L419](../../../packages/payload/src/config/sanitize.ts#L408-L419) | edit locks |
| `payload-preferences` | injected at [sanitize.ts#L421-L428](../../../packages/payload/src/config/sanitize.ts#L421-L428) | per-user UI state |
| `payload-migrations` | [packages/payload/src/database/migrations](../../../packages/payload/src/database/migrations) | applied-migration ledger |

## Transactions: the consistency story

- Begin: [initTransaction.ts#L9-L35](../../../packages/payload/src/utilities/initTransaction.ts#L9-L35) — request-scoped, carried on `req`, ownership via `shouldCommit`.
- SQL mechanics: [drizzle/src/transactions/beginTransaction.ts#L27-L64](../../../packages/drizzle/src/transactions/beginTransaction.ts#L27-L64) — the lifted-promise trick; sessions keyed by UUID.
- Commit/rollback: [commitTransaction.ts](../../../packages/payload/src/utilities/commitTransaction.ts) / [killTransaction.ts](../../../packages/payload/src/utilities/killTransaction.ts) in every operation's happy/catch path.
- **Consistency expectation**: main doc + version row + relationship rows are atomic *if* every nested call passes `req`. MongoDB transactions require replica sets; standalone Mongo = no transactions; the code path degrades silently ([initTransaction.ts#L23-L34](../../../packages/payload/src/utilities/initTransaction.ts#L23-L34) returns `false`). **Isolation** level is whatever the DB defaults to — assume read-committed on Postgres; don't claim serializability in interviews.

## Migrations

Adapters ship `migrate`, `migrate:down/refresh/reset/status`, `migrate:fresh` ([drizzle/src/migrate*.ts](../../../packages/drizzle/src)). Dev flow on SQL uses push-style sync for test configs; production flow is generated migration files committed to the repo (`payload migrate:create` in user projects — **inferred** from CLI in [packages/payload/src/bin](../../../packages/payload/src/bin)).

### How to safely change schema here

1. Additive first (new nullable field) → deploy → backfill (a script or hook) → tighten (`required: true`) later. Field removal: reverse order. This is the classic **expand/contract** migration pattern; it applies verbatim because the config *is* the schema.
2. Renaming a field is a **data migration**, not a rename: old column data won't follow the config change. On SQL, write a migration; on Mongo, a backfill script.
3. Changing a field *type* (text → relationship) is effectively drop + create. Treat as destructive; plan **rollback** (what restores the old column?) before merging.

## Query layer

- `Where` is a portable query AST (`equals`, `contains`, `in`, `and/or`) validated against the field tree before hitting the DB ([validateQueryPaths](../../../packages/payload/src/database/queryValidation/validateQueryPaths.ts), called at [find.ts#L179-L208](../../../packages/payload/src/collections/operations/find.ts#L179-L208)). This validation is also an authorization layer — you can't filter on fields you can't read.
- Population is depth-based and batched through the dataloader ([dataloader.ts#L13-L20](../../../packages/payload/src/collections/dataloader.ts#L13-L20)) — the N+1 answer.
- Pagination defaults to `limit: 10` ([find.ts#L148-L150](../../../packages/payload/src/collections/operations/find.ts#L148-L150)); `limit: 0` disables it — flag any handler doing that on user input.

## Failure modes to know

- Hook does `payload.update()` without `req` → write outside transaction → phantom rows after rollback. (The repo's most common user bug; interview-ready example of why "pass the context object" conventions exist.)
- Long-running work inside the transaction window (external fetch during create with uploads) → connection/lock held → pool exhaustion under load.
- Cross-adapter behavior drift: features must be tested against mongo+postgres+sqlite (`test:int:postgres` etc.) precisely because one contract hides three engines.

## Drill

Design the storage for a `posts` collection with a localized `title`, an `authors` relationship (hasMany), and drafts enabled — draw the Postgres tables you *expect*, then check against [packages/drizzle/src/schema](../../../packages/drizzle/src/schema) traversal (or `pnpm run dev:postgres` + inspect). Self-grade — Basic: main table + relationships table. Solid: `_locales` table with locale+parent composite key. Strong: `_v` version tables including their own locales table, and you can say why version rows duplicate full doc snapshots rather than diffs (restore simplicity > storage).

## Interview angle

- "How would you version documents?" / "Design a schema for a CMS" → this file is the walkthrough. → [08-interview-prep/03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q5–Q10.
- "How do you migrate a production schema safely?" → expand/contract with the config-compiles-to-schema twist.
