# Reading Map

## Mental Model In One Paragraph

This repository is a CMS platform factory: generated Next routes in `app/` are the storefront doors, `packages/next` decides which admin view or API handler receives each request, `packages/ui` renders the admin cockpit, `packages/payload` enforces CMS domain rules like collections, access, hooks, versions, uploads, and local APIs, and database adapters under `packages/db-*` turn those operations into MongoDB, Postgres, SQLite, or other storage calls [app/(payload)/api/[...slug]/route.ts:1-10] [app/(payload)/admin/[[...segments]]/page.tsx:1-24] [packages/next/src/routes/rest/index.ts:8-48] [packages/ui/src/views/List/index.tsx:40-122] [packages/payload/src/collections/operations/find.ts:60-116] [packages/db-postgres/src/index.ts:69-130].

## Top 10 Files To Read In Order

1. `CLAUDE.md` [CLAUDE.md:5-31]  
   Why now: it gives the official repo map. Understand first: this is a monorepo CMS platform. Explain after: which package owns core CMS, admin UI, Next integration, database adapters, and tests.

2. `package.json` [package.json:1-10] [package.json:20-95] [package.json:145-159]  
   Why now: scripts reveal the working habits of the repo. Understand first: pnpm and Turbo drive builds and tests. Explain after: how to run dev, build core, generate types, run integration tests, and start Docker services.

3. `test/_community/config.ts` [test/_community/config.ts:14-46]  
   Why now: it is the default dev config used by `pnpm run dev`. Understand first: the dev server is test-config-driven. Explain after: collections, globals, seed user, seed post, editor, and generated types.

4. `app/(payload)/admin/[[...segments]]/page.tsx` [app/(payload)/admin/[[...segments]]/page.tsx:1-24]  
   Why now: it is the admin UI entry point. Understand first: generated Next page files delegate. Explain after: metadata and page rendering both hand off to `@payloadcms/next/views`.

5. `packages/next/src/views/Root/index.tsx` [packages/next/src/views/Root/index.tsx:39-69] [packages/next/src/views/Root/index.tsx:117-159] [packages/next/src/views/Root/index.tsx:176-193] [packages/next/src/views/Root/index.tsx:276-359]  
   Why now: it is the admin router brain. Understand first: route segments identify collections, globals, and views. Explain after: how route validation, permissions, redirects, client config, and templates work.

6. `packages/next/src/views/List/index.tsx` [packages/next/src/views/List/index.tsx:84-153] [packages/next/src/views/List/index.tsx:202-230] [packages/next/src/views/List/index.tsx:328-344]  
   Why now: it is a complete server-side feature. Understand first: list view is not only a React table. Explain after: preferences, filters, access-aware database reads, and table rendering.

7. `packages/ui/src/views/List/index.tsx` [packages/ui/src/views/List/index.tsx:40-122] [packages/ui/src/views/List/index.tsx:182-352]  
   Why now: it shows client composition. Understand first: providers hold table columns, selection, relationships, and query data. Explain after: how data becomes admin UI.

8. `app/(payload)/api/[...slug]/route.ts` and `packages/next/src/routes/rest/index.ts` [app/(payload)/api/[...slug]/route.ts:1-10] [packages/next/src/routes/rest/index.ts:8-48]  
   Why now: they show the REST entry. Understand first: HTTP methods are generated handlers. Explain after: how a slug path becomes a Payload endpoint path.

9. `packages/payload/src/utilities/handleEndpoints.ts` [packages/payload/src/utilities/handleEndpoints.ts:63-76] [packages/payload/src/utilities/handleEndpoints.ts:134-180] [packages/payload/src/utilities/handleEndpoints.ts:215-273]  
   Why now: it is the API dispatcher. Understand first: endpoints are matched after route normalization. Explain after: request creation, collection/global detection, endpoint matching, CORS, and error handling.

10. `packages/payload/src/collections/operations/find.ts` [packages/payload/src/collections/operations/find.ts:60-116] [packages/payload/src/collections/operations/find.ts:122-174] [packages/payload/src/collections/operations/find.ts:187-222] [packages/payload/src/collections/operations/find.ts:323-343]  
    Why now: it is the read operation behind list pages and REST reads. Understand first: operations are where domain rules live. Explain after: before-operation hooks, access, query sanitation, database read, locks, and after-read hooks.

## The 3 Most Important Data Flows

1. Admin list view flow: URL `/admin/collections/posts` enters generated Next page, `RootPage` resolves segments, `initReq` builds request/auth/permissions, `renderListView` builds query and calls `req.payload.find`, `DefaultListView` renders controls/table/empty state [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [packages/next/src/views/Root/index.tsx:64-144] [packages/next/src/utilities/initReq.ts:31-116] [packages/next/src/views/List/index.tsx:328-344] [packages/ui/src/views/List/index.tsx:182-352].

2. REST collection read flow: `GET /api/posts` enters generated route, Next REST handler builds the path, `handleEndpoints` creates `PayloadRequest`, matches the collection `findHandler`, `findHandler` parses query params, and `findOperation` performs access-aware database read [app/(payload)/api/[...slug]/route.ts:3-10] [packages/next/src/routes/rest/index.ts:34-45] [packages/payload/src/utilities/handleEndpoints.ts:134-180] [packages/payload/src/collections/endpoints/find.ts:10-38] [packages/payload/src/collections/operations/find.ts:122-222].

3. Admin form submit flow: `Form` reduces field state into data, optionally revalidates, serializes form data, sends a request with `requests[method]`, then merges server state or shows errors [packages/ui/src/forms/Form/index.tsx:248-360] [packages/ui/src/forms/Form/index.tsx:389-470].

## 10-Question Pre-Reading Checklist

1. Which package owns the generated Next route exports? Strong answer: `@payloadcms/next/routes` is imported by generated API files [app/(payload)/api/[...slug]/route.ts:3-10].
2. Which package owns collection operations? Strong answer: `packages/payload/src/collections/operations/*`, exported from `packages/payload/src/index.ts` [packages/payload/src/index.ts:1385-1397].
3. Which package owns admin client components? Strong answer: `packages/ui/src`, with client components such as `DefaultListView` [packages/ui/src/views/List/index.tsx:1-40].
4. How does a request become a Payload request? Strong answer: `createPayloadRequest` adds payload, i18n, query, locale, route params, and user [packages/payload/src/utilities/createPayloadRequest.ts:26-137].
5. Where is admin auth enforced? Strong answer: `RootPage` redirects when `permissions.canAccessAdmin` is false and route is not public/custom [packages/next/src/views/Root/index.tsx:146-159].
6. Where are default collection REST endpoints defined? Strong answer: `defaultCollectionEndpoints` maps methods and paths to handlers [packages/payload/src/collections/endpoints/index.ts:19-93].
7. Where is list state held in the browser? Strong answer: `ListQueryProvider` stores `query`, `modified`, and handlers for page/search/sort/where [packages/ui/src/providers/ListQuery/index.tsx:20-59] [packages/ui/src/providers/ListQuery/index.tsx:99-133].
8. Where do database adapters plug in? Strong answer: `Payload.init` creates `this.db` from `config.db.init` and connects it [packages/payload/src/index.ts:901-912].
9. What proves TypeScript strictness matters here? Strong answer: base tsconfig enables `strict`, `noUncheckedIndexedAccess`, and `noImplicitOverride` [tsconfig.base.json:2-7].
10. How does default dev data get seeded? Strong answer: `_community` config creates a dev user and example post in `onInit` [test/_community/config.ts:27-42].

## Red Flags Checklist For Review And Architecture Reading

- A local API call omits `overrideAccess: false` where user-facing data is being read or changed; list view shows the safer pattern [packages/next/src/views/List/index.tsx:328-344].
- A URL is assembled manually when `formatAdminURL` is already used throughout route code [packages/next/src/routes/rest/index.ts:36-43] [packages/ui/src/views/List/index.tsx:134-160].
- A client hook receives unstable inline objects and then stringifies them into effect dependencies; `usePayloadAPI` depends on `search` derived from `params` [packages/ui/src/hooks/usePayloadAPI.ts:40-48] [packages/ui/src/hooks/usePayloadAPI.ts:50-101].
- A collection access function is bypassed by setting `overrideAccess` incorrectly; `findOperation` only calls `executeAccess` when `overrideAccess` is false [packages/payload/src/collections/operations/find.ts:122-142].
- A new endpoint ignores CORS/merged response headers; `handleEndpoints` wraps handler output with `headersWithCors` and `mergeHeaders` [packages/payload/src/utilities/handleEndpoints.ts:264-273].
- A DB adapter depends on default transaction no-ops without making that decision explicit; `createDatabaseAdapter` provides null transaction functions by default [packages/payload/src/database/createDatabaseAdapter.ts:18-24] [packages/payload/src/database/createDatabaseAdapter.ts:40-62].
- A generated file is edited directly; generated route files warn that they can be rewritten [app/(payload)/api/[...slug]/route.ts:1-2] [app/(payload)/admin/[[...segments]]/page.tsx:1-2].
- A form submit path forgets to handle server validation state; `Form` replaces field state when `beforeSubmit` returns invalid fields [packages/ui/src/forms/Form/index.tsx:321-346].
- A list feature changes visible columns but forgets forced select fields such as upload thumbnails, `_order`, or `_status` [packages/next/src/views/List/index.tsx:257-280].
- A REST query path is used without validation; `findOperation` validates query paths before database reads [packages/payload/src/collections/operations/find.ts:179-185] [packages/payload/src/collections/operations/find.ts:203-208].

## Extra Study Routine: One Feature In Four Lenses

Use this routine when a file feels too large. Pick one feature, such as the admin list view, and inspect it through four lenses instead of reading top to bottom.

1. Route lens: where does the request enter?
2. Server lens: where are permissions, query state, and data fetching prepared?
3. Client lens: where does browser state live?
4. Operation lens: where are domain rules and database calls enforced?

Example for the admin list view:

- Route lens: generated admin page delegates to `RootPage` [app/(payload)/admin/[[...segments]]/page.tsx:19-24].
- Server lens: `renderListView` builds list view data and calls `req.payload.find` [packages/next/src/views/List/index.tsx:84-153] [packages/next/src/views/List/index.tsx:328-344].
- Client lens: `DefaultListView` and providers render table behavior [packages/ui/src/views/List/index.tsx:182-352].
- Operation lens: `findOperation` enforces access, validates query paths, reads from the database, and runs hooks [packages/payload/src/collections/operations/find.ts:122-222] [packages/payload/src/collections/operations/find.ts:323-343].

Learning reinforcement:

- Payload docs: https://payloadcms.com/docs/getting-started/what-is-payload
- Next.js route handlers: https://nextjs.org/docs/app/getting-started/route-handlers
- React Learn: https://react.dev/learn
