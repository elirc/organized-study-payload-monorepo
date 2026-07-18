# Architecture Reference Suite

## Doc 1: Junior Onboarding Guide

Start by understanding that this is a Payload CMS monorepo using pnpm workspaces and Turbo. The root package is private, ESM-based, and declares workspaces for packages and tests [package.json:1-10]. The workspace file includes packages, tools, test, and selected templates [pnpm-workspace.yaml:1-8].

Day-one route:

1. Read `CLAUDE.md` for package ownership [CLAUDE.md:5-31].
2. Read scripts in `package.json` for dev/build/test commands [package.json:20-95] [package.json:145-159].
3. Read `_community` config because `pnpm run dev` defaults to it [test/dev.ts:34-50] [test/_community/config.ts:14-46].
4. Read generated admin and API routes to see handoff points [app/(payload)/admin/[[...segments]]/page.tsx:1-24] [app/(payload)/api/[...slug]/route.ts:1-10].
5. Read `RootPage`, `renderListView`, `DefaultListView`, and `findOperation` in that order [packages/next/src/views/Root/index.tsx:39-159] [packages/next/src/views/List/index.tsx:84-153] [packages/ui/src/views/List/index.tsx:40-122] [packages/payload/src/collections/operations/find.ts:60-222].

Run locally with `pnpm install`, `pnpm docker:start`, `pnpm run build:core`, and `pnpm run dev`; this is reconstructed from the quick start, script definitions, environment example, and dev script [CLAUDE.md:33-38] [package.json:21-22] [package.json:76-87] [`.env.example`:1-22] [test/dev.ts:70-87].

## Doc 2: Mid-Level Architecture Guide

The architecture uses delegation instead of duplicated feature code. Generated routes delegate to `packages/next`; `packages/next` adapts Next routes/views to Payload request objects; `packages/payload` owns collection operations; database adapters hide storage differences [app/(payload)/api/[...slug]/route.ts:3-10] [packages/next/src/routes/rest/index.ts:8-48] [packages/payload/src/collections/operations/find.ts:122-222] [packages/payload/src/database/createDatabaseAdapter.ts:24-62].

Key contracts:

- Admin page contract: `RootPage({ config, importMap, params, searchParams })` [app/(payload)/admin/[[...segments]]/page.tsx:22-24].
- REST route contract: method exports from `REST_GET`, `REST_POST`, `REST_PATCH`, `REST_DELETE`, and `REST_OPTIONS` [app/(payload)/api/[...slug]/route.ts:6-10].
- Request contract: `createPayloadRequest` attaches payload, i18n, locale, query, route params, data loader, and user [packages/payload/src/utilities/createPayloadRequest.ts:95-137].
- Operation contract: `findOperation` accepts a named object and returns typed paginated docs [packages/payload/src/collections/operations/find.ts:38-65].

Primary data flow: admin list route -> `RootPage` -> `initReq` -> `renderListView` -> `req.payload.find` -> `findOperation` -> DB adapter -> `DefaultListView` [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [packages/next/src/views/Root/index.tsx:123-144] [packages/next/src/views/List/index.tsx:328-344] [packages/payload/src/collections/operations/find.ts:203-222] [packages/ui/src/views/List/index.tsx:182-352].

## Doc 3: Senior Ownership Guide

Watch these ownership surfaces:

- Security: preserve operation-level access and route-level admin redirects [packages/next/src/views/List/index.tsx:328-344] [packages/next/src/views/Root/index.tsx:146-159] [packages/payload/src/auth/executeAccess.ts:13-42].
- Runtime boundaries: generated files should remain generated handoff points [app/(payload)/api/[...slug]/route.ts:1-10] [app/(payload)/admin/[[...segments]]/page.tsx:1-24].
- Query performance: list view uses narrow select fields and should not regress into full-document reads [packages/next/src/views/List/index.tsx:257-280].
- Central request logic: `handleEndpoints`, `createPayloadRequest`, and `initReq` affect many routes [packages/payload/src/utilities/handleEndpoints.ts:63-76] [packages/payload/src/utilities/createPayloadRequest.ts:26-137] [packages/next/src/utilities/initReq.ts:31-116].
- Type debt: adapter factory has central `@ts-expect-error` debt [packages/payload/src/database/createDatabaseAdapter.ts:18-24] [packages/payload/src/database/createDatabaseAdapter.ts:40-62].

## Doc 4: Code Review Guide

Review in this order:

1. Identify layer. Generated route, Next view, UI component, Payload operation, DB adapter, or test? Evidence for layer ownership lives in package structure and imports [CLAUDE.md:5-31].
2. Check access. User-facing reads/writes should pass `overrideAccess: false`, `req`, and user context when using local APIs [packages/next/src/views/List/index.tsx:328-344].
3. Check request shape. REST changes should preserve `PayloadRequest` fields and endpoint matching [packages/payload/src/utilities/createPayloadRequest.ts:95-137] [packages/payload/src/utilities/handleEndpoints.ts:215-273].
4. Check query sanitation. Reads should validate query paths, sanitize select/where/sort, and combine access constraints [packages/payload/src/collections/operations/find.ts:108-116] [packages/payload/src/collections/operations/find.ts:154-174] [packages/payload/src/collections/operations/find.ts:203-208].
5. Check client state. Query changes should go through `ListQueryProvider` handlers rather than ad hoc URL mutation [packages/ui/src/providers/ListQuery/index.tsx:61-133].
6. Check tests. Use unit tests for pure utilities, integration tests for operations, and e2e for UI flows; Vitest projects show current separation [vitest.config.ts:40-105].

## Doc 5: Debugging Guide

For an admin list bug:

1. Confirm route params in `RootPage` by mapping URL segments to `collectionConfig` [packages/next/src/views/Root/index.tsx:64-95].
2. Confirm request initialization and permissions in `initReq` [packages/next/src/utilities/initReq.ts:47-116].
3. Confirm query/preset merging in `renderListView` [packages/next/src/views/List/index.tsx:134-153] [packages/next/src/views/List/index.tsx:183-230].
4. Confirm database read arguments at `req.payload.find` [packages/next/src/views/List/index.tsx:328-344].
5. Confirm operation-level access and query sanitation in `findOperation` [packages/payload/src/collections/operations/find.ts:122-174].
6. Confirm client rendering state in `DefaultListView` and `ListQueryProvider` [packages/ui/src/views/List/index.tsx:86-122] [packages/ui/src/providers/ListQuery/index.tsx:165-186].

For a REST bug:

1. Confirm generated route method export [app/(payload)/api/[...slug]/route.ts:6-10].
2. Confirm path formatting in Next REST handler [packages/next/src/routes/rest/index.ts:34-45].
3. Confirm API base path stripping and collection/global detection [packages/payload/src/utilities/handleEndpoints.ts:145-193].
4. Confirm endpoint match and handler invocation [packages/payload/src/utilities/handleEndpoints.ts:215-273].
5. Confirm thin handler to operation handoff [packages/payload/src/collections/endpoints/find.ts:10-38] [packages/payload/src/collections/endpoints/create.ts:11-46].

## Doc 6: Change Playbook

To add or modify a feature:

1. Start from the user-visible route or UI. Generated admin routes delegate to `RootPage`, so route behavior belongs in `packages/next` or config, not generated files [app/(payload)/admin/[[...segments]]/page.tsx:1-24].
2. Find the server data owner. For collection lists, that is `renderListView` [packages/next/src/views/List/index.tsx:84-153].
3. Find the client state owner. For list query controls, that is `ListQueryProvider`; for document forms, that is `Form` and `useField` [packages/ui/src/providers/ListQuery/index.tsx:20-186] [packages/ui/src/forms/Form/index.tsx:60-177] [packages/ui/src/forms/useField/index.tsx:27-180].
4. Find the operation owner. For reads, use `findOperation`; for creates, use `createOperation` [packages/payload/src/collections/operations/find.ts:60-65] [packages/payload/src/collections/operations/create.ts:64-69].
5. Preserve security defaults. Copy the safe local API pattern with `overrideAccess: false`, `req`, and `user` [packages/next/src/views/List/index.tsx:328-344].
6. Add tests at the lowest layer that can prove the behavior. Vitest projects separate unit and integration tests [vitest.config.ts:40-91].
7. Run targeted scripts first, then broader scripts. Use `pnpm run test:unit`, `pnpm run test:int`, or database-specific integration scripts [package.json:145-159].

## Doc 7: Interview Walkthrough

Use this explanation:

"This codebase is Payload CMS as a monorepo. Generated Next app files are small because they delegate to package code. The admin page calls `RootPage`, which resolves route segments, initializes the request, checks permissions, chooses a view, and renders it through templates [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [packages/next/src/views/Root/index.tsx:39-159] [packages/next/src/views/Root/index.tsx:276-359]. The REST route exports method handlers from `@payloadcms/next/routes`; those call `handleEndpoints`, which normalizes paths, creates a `PayloadRequest`, finds collection/global endpoints, and invokes handlers [app/(payload)/api/[...slug]/route.ts:3-10] [packages/next/src/routes/rest/index.ts:34-45] [packages/payload/src/utilities/handleEndpoints.ts:134-180] [packages/payload/src/utilities/handleEndpoints.ts:215-273]."

Then walk through one concrete feature:

"For a collection list, `renderListView` checks permissions, merges preferences and filters, selects only needed fields, calls `req.payload.find` with access preserved, then renders a client list component [packages/next/src/views/List/index.tsx:126-153] [packages/next/src/views/List/index.tsx:257-280] [packages/next/src/views/List/index.tsx:328-344]. The client list uses providers for columns, selection, document selection, and pagination [packages/ui/src/views/List/index.tsx:182-352]. Under the hood, `findOperation` enforces access, sanitizes query shape, calls the database adapter, and runs read hooks [packages/payload/src/collections/operations/find.ts:122-222] [packages/payload/src/collections/operations/find.ts:323-343]."

## Doc 8: Example Review Comments

Use these as patterns when practicing code review.

Access-control concern:

```text
This local API read appears to run in a user-facing admin path. Can we pass `overrideAccess: false` and the current `user` so collection access rules still apply? The list view uses that pattern before calling `req.payload.find` [packages/next/src/views/List/index.tsx:328-344].
```

Client/server boundary concern:

```text
This import pulls server config into a component that looks client-side. Can we keep the config read in the server view and pass only serializable props to the client component? The generated route and `RootPage` handoff keep that boundary explicit [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [packages/next/src/views/Root/index.tsx:39-159].
```

Performance concern:

```text
This list query appears to fetch full documents for a table-only display. Can we preserve the existing forced select/narrow select behavior so thumbnails, order fields, and statuses are included without pulling unnecessary data [packages/next/src/views/List/index.tsx:257-280]?
```

Test concern:

```text
This changes operation behavior rather than only UI rendering. A focused integration test would prove access/query behavior closer to the owner layer than an e2e-only check [vitest.config.ts:40-105].
```
