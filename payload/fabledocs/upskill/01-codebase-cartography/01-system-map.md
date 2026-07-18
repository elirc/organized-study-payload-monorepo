# System Map

## Shape: a pnpm/Turbo monorepo with one engine and many adapters

Workspaces are `packages/*` and `test/*` ([pnpm-workspace.yaml](../../../pnpm-workspace.yaml), [package.json](../../../package.json)). Turbo ([turbo.json](../../../turbo.json)) orchestrates builds; source in `src/`, compiled output in `dist/` per package.

```
                        ┌──────────────────────────────┐
   Browser (admin UI)   │ packages/ui  (RSC + client)  │
        │               └──────────────┬───────────────┘
        ▼                              │ server functions / props
┌───────────────────┐   ┌──────────────▼───────────────┐
│ Next.js app       │──▶│ packages/next                │  routes, views, handlers
│ (app/ in root or  │   └──────────────┬───────────────┘
│  user's project)  │                  │ calls operations
└───────────────────┘   ┌──────────────▼───────────────┐
   REST / GraphQL ─────▶│ packages/payload (the engine)│  config, operations, hooks,
   Local API (server) ─▶│  auth · collections · fields │  access, versions, queues,
                        │  uploads · queues · versions │  uploads, errors, i18n
                        └──────────────┬───────────────┘
                                       │ payload.db.* (adapter contract)
        ┌──────────────┬───────────────┼────────────────┬─────────────┐
        ▼              ▼               ▼                ▼             ▼
  db-mongodb      db-postgres      db-sqlite     db-vercel-postgres  db-d1-sqlite
   (Mongoose)      └──────── packages/drizzle (shared Drizzle layer) ────────┘
```

## Ownership map

| Area | Package/dir | Owns | Must NOT own |
| --- | --- | --- | --- |
| Core engine | [packages/payload/src](../../../packages/payload/src) | Config sanitization, CRUD operations, hooks, access, auth, versions, queues, uploads, errors | React, HTTP framing, SQL/Mongo specifics |
| Admin UI | [packages/ui/src](../../../packages/ui/src) | React Server + Client Components, form state, fields, views | Business rules; it calls operations, never the DB |
| Next binding | [packages/next/src](../../../packages/next/src) | Route handlers ([routes/rest/index.ts](../../../packages/next/src/routes/rest/index.ts#L8-L61)), admin page templates, `withPayload` config wrapper | Operation logic |
| DB adapters | [packages/db-*](../../../packages) + [packages/drizzle/src](../../../packages/drizzle/src) | Implement the `payload.db` contract: `create`, `find`, `beginTransaction`, `createVersion`, migrations | Access control, hooks |
| GraphQL | [packages/graphql/src](../../../packages/graphql/src) | Schema generation from config, resolvers delegating to the same operations | Its own authorization |
| Rich text | [packages/richtext-lexical/src](../../../packages/richtext-lexical/src) | Lexical editor, feature system, HTML/JSX converters | — |
| Plugins | [packages/plugin-*](../../../packages) | Config-transform functions (SEO, multi-tenant, stripe, search…) | Core patches |
| Storage/email | [packages/storage-*](../../../packages), [packages/email-*](../../../packages) | Cloud file storage, mail transports behind adapter interfaces | — |
| Test lab | [test/](../../../test) | One mini Payload config per feature + `int.spec.ts` (Vitest) + `e2e.spec.ts` (Playwright) | — |
| Docs | [docs/](../../../docs) | Published documentation (payloadcms.com) | — |
| Tooling | [tools/](../../../tools), [scripts/](../../../scripts) | Releaser, generators | — |

## Public interfaces vs private internals

**Public (changing these is a breaking change — a *contract*):**
- The config types: `CollectionConfig`, `Field`, `Access`, hooks ([packages/payload/src/collections/config/types.ts](../../../packages/payload/src/collections/config/types.ts)).
- The Local API surface: `payload.create/find/findByID/update/delete/login...` ([packages/payload/src/index.ts](../../../packages/payload/src/index.ts)).
- REST routes `/api/:collection[/:id]`, `/api/globals/:slug`, auth endpoints; GraphQL schema.
- The `payload.db` adapter contract ([packages/payload/src/database/types.ts](../../../packages/payload/src/database/types.ts)) — third-party adapters implement it.
- Package `exports` maps in each `package.json` (RSC-safe entry points).

**Private:** everything under `src/` not re-exported through an `exports/` barrel; the internal shape of form state; drizzle table-building internals; the `payload-jobs`, `payload-locked-documents`, `payload-preferences` system collections' storage layout.

**Senior noticing:** the engine/adapter split means *every* feature (versions, joins, transactions) must be expressible in the adapter contract — that is why `payload.db` has ~40 methods and why some features degrade per-database (e.g. transactions require `beginTransaction` to exist: [initTransaction.ts#L23-L33](../../../packages/payload/src/utilities/initTransaction.ts#L23-L33)).

## Drill

Without looking, sketch the diagram above from memory, then diff against this page. **Self-grade** — Basic: three boxes (UI, engine, DB). Solid: the `packages/next` layer and the adapter contract are present. Strong: you can name where access control and transactions live and why GraphQL/REST converge on the same operations (single choke point = consistent authorization).
