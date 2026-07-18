# Architectural Cartographer Journal

## First-Pass Mental Model

Payload in this repository is a CMS platform monorepo, not a single product app. The root `package.json` declares `payload-monorepo`, marks the repo private, uses ESM, and defines workspaces for `packages/*` and `test/*` [package.json:1-10]. The workspace file expands the practical workspace to `packages/*`, `tools/*`, `test`, and selected templates [pnpm-workspace.yaml:1-8]. The central product split is: generated Next app routes in `app/`, framework integration in `packages/next/src`, reusable admin UI in `packages/ui/src`, CMS operations and adapters in `packages/payload/src`, database adapters in `packages/db-*`, and feature tests under `test/` [CLAUDE.md:5-31].

## Important Discoveries

- Generated files are part of the runtime story. The REST route at `app/(payload)/api/[...slug]/route.ts` is generated and delegates HTTP methods to `@payloadcms/next/routes` [app/(payload)/api/[...slug]/route.ts:1-10].
- The admin page is also generated and delegates rendering to `RootPage` from `@payloadcms/next/views` [app/(payload)/admin/[[...segments]]/page.tsx:1-24].
- `RootPage` resolves route segments into collection or global context, initializes the request, checks admin access, chooses a view, and wraps it in the correct template [packages/next/src/views/Root/index.tsx:39-69] [packages/next/src/views/Root/index.tsx:117-159] [packages/next/src/views/Root/index.tsx:176-193] [packages/next/src/views/Root/index.tsx:326-359].
- REST API requests flow through `packages/next/src/routes/rest/index.ts`, which normalizes the slug path and calls `handleEndpoints` [packages/next/src/routes/rest/index.ts:8-48].
- `handleEndpoints` creates a `PayloadRequest`, strips the API base path, detects collection/global routes, matches endpoint definitions with `path-to-regexp`, and calls the selected handler [packages/payload/src/utilities/handleEndpoints.ts:134-180] [packages/payload/src/utilities/handleEndpoints.ts:215-273].
- Default collection endpoints include list, create, delete, find by ID, versions, duplicate, and update routes [packages/payload/src/collections/endpoints/index.ts:19-93].
- A collection list view is a strong teaching path because the server view reads preferences and permissions, builds a query, calls `req.payload.find`, then hands data to a client UI component [packages/next/src/views/List/index.tsx:126-153] [packages/next/src/views/List/index.tsx:202-230] [packages/next/src/views/List/index.tsx:328-344] [packages/ui/src/views/List/index.tsx:40-122].
- Form state is important and non-trivial. `Form` manages disabled, submitted, validity, initializing, processing, background processing, modified state, reducer-backed field state, validation, submit, toasts, and request dispatch [packages/ui/src/forms/Form/index.tsx:60-177] [packages/ui/src/forms/Form/index.tsx:248-470].
- TypeScript is intentionally strict. The base config enables `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, declarations, NodeNext modules, and path aliases for workspace packages [tsconfig.base.json:2-33] [tsconfig.base.json:33-95].

## Why These Files Were Chosen

- `app/(payload)/admin/[[...segments]]/page.tsx` and `app/(payload)/api/[...slug]/route.ts` are the generated handoff points from a Next app into Payload [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [app/(payload)/api/[...slug]/route.ts:3-10].
- `packages/next/src/views/Root/index.tsx` teaches admin routing, auth redirects, view selection, server/client prop boundaries, and templates [packages/next/src/views/Root/index.tsx:64-119] [packages/next/src/views/Root/index.tsx:146-159] [packages/next/src/views/Root/index.tsx:276-324].
- `packages/next/src/views/List/index.tsx` teaches server-side list data assembly, query preferences, permissions, database reads, and table slot rendering [packages/next/src/views/List/index.tsx:84-153] [packages/next/src/views/List/index.tsx:328-368].
- `packages/ui/src/views/List/index.tsx` teaches client composition, provider nesting, selection, hierarchy mode, empty state, and pagination [packages/ui/src/views/List/index.tsx:40-122] [packages/ui/src/views/List/index.tsx:182-352].
- `packages/ui/src/providers/ListQuery/index.tsx` teaches URL-driven state and client query mutation [packages/ui/src/providers/ListQuery/index.tsx:20-59] [packages/ui/src/providers/ListQuery/index.tsx:61-97] [packages/ui/src/providers/ListQuery/index.tsx:165-186].
- `packages/payload/src/collections/operations/find.ts` teaches access control, select sanitization, where sanitization, database calls, lock metadata, and field hooks [packages/payload/src/collections/operations/find.ts:60-116] [packages/payload/src/collections/operations/find.ts:122-174] [packages/payload/src/collections/operations/find.ts:187-222] [packages/payload/src/collections/operations/find.ts:323-343].

## Where a Junior Might Get Confused

- `app/` looks tiny, but that is because generated routes delegate to packages. The real behavior sits behind imports such as `@payloadcms/next/routes` and `@payloadcms/next/views` [app/(payload)/api/[...slug]/route.ts:3-10] [app/(payload)/admin/[[...segments]]/page.tsx:5-24].
- The list view exists twice: a server renderer in `packages/next/src/views/List/index.tsx` and a client component in `packages/ui/src/views/List/index.tsx` [packages/next/src/views/List/index.tsx:84-88] [packages/ui/src/views/List/index.tsx:1-40].
- The word "collection" is domain language, not just a JavaScript collection. A collection config defines admin behavior, fields, endpoints, hooks, timestamps, upload behavior, and versions [packages/payload/src/collections/config/defaults.ts:57-115].
- Auth and access are separate. Auth strategies identify the user, while access functions decide whether an operation may proceed [packages/payload/src/auth/executeAuthStrategies.ts:5-38] [packages/payload/src/auth/executeAccess.ts:13-42].

## Where a Mid-Level Engineer Should Slow Down

- Query state is split across server-derived preferences, URL search params, and client mutation. `renderListView` upserts preferences and normalizes the query, while `ListQueryProvider` updates URL state or drawer callbacks [packages/next/src/views/List/index.tsx:134-153] [packages/ui/src/providers/ListQuery/index.tsx:45-59] [packages/ui/src/providers/ListQuery/index.tsx:61-97].
- Access control must be preserved when calling local APIs. The list view uses `overrideAccess: false` and passes `user` and `req` into `req.payload.find` [packages/next/src/views/List/index.tsx:328-344].
- The form system keeps refs in parallel with React state to avoid stale values during background processing and submit flows [packages/ui/src/forms/Form/index.tsx:121-162].

## Where a Senior Engineer Should Be Skeptical

- The `handleEndpoints` override path has a likely typo: when adding fallback locale from JSON data, it appends `data.depth` instead of `data.fallbackLocale` [packages/payload/src/utilities/handleEndpoints.ts:96-107].
- `createDatabaseAdapter` still contains multiple `@ts-expect-error` comments described as vestiges from before strict TypeScript; this is honest technical debt in a central adapter factory [packages/payload/src/database/createDatabaseAdapter.ts:18-24] [packages/payload/src/database/createDatabaseAdapter.ts:40-62].
- `usePayloadAPI` stringifies `params` directly in render and includes the resulting `search` string in the effect dependency list. That may be fine for simple params, but it deserves attention when callers pass unstable object references [packages/ui/src/hooks/usePayloadAPI.ts:40-48] [packages/ui/src/hooks/usePayloadAPI.ts:50-101].

## How To Use Checkpoints For Self-Study

Treat every checkpoint like a code review rehearsal. Strong answers should quote a path and line range, identify the owner of a behavior, explain the data shape moving through it, and name one failure mode. For example, a strong answer about list data should mention route resolution in `RootPage`, request initialization through `initReq`, permission/query handling in `renderListView`, the call to `req.payload.find`, and client rendering in `DefaultListView` [packages/next/src/views/Root/index.tsx:123-144] [packages/next/src/utilities/initReq.ts:31-116] [packages/next/src/views/List/index.tsx:126-153] [packages/next/src/views/List/index.tsx:328-344] [packages/ui/src/views/List/index.tsx:182-352].
