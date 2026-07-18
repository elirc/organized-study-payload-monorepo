# Mid-Level Engineer Guide

## Full-Stack Architecture Diagram

```text
Browser
  |
  | /admin/collections/:slug or /api/:slug
  v
Generated Next app routes
  - admin page delegates to RootPage [app/(payload)/admin/[[...segments]]/page.tsx:19-24]
  - REST route delegates methods to @payloadcms/next/routes [app/(payload)/api/[...slug]/route.ts:3-10]
  |
  v
packages/next
  - RootPage resolves admin route, initializes req, checks permissions, renders view [packages/next/src/views/Root/index.tsx:39-159]
  - REST handler formats API path and calls handleEndpoints [packages/next/src/routes/rest/index.ts:34-45]
  |
  v
packages/payload
  - createPayloadRequest/initReq attach payload, i18n, user, query, locale [packages/payload/src/utilities/createPayloadRequest.ts:26-137] [packages/next/src/utilities/initReq.ts:31-116]
  - endpoint dispatcher matches collection/global endpoints [packages/payload/src/utilities/handleEndpoints.ts:145-180] [packages/payload/src/utilities/handleEndpoints.ts:215-273]
  - operations enforce access, hooks, query sanitation, and DB calls [packages/payload/src/collections/operations/find.ts:122-222]
  |
  v
Database adapter
  - Payload initializes config.db and connects [packages/payload/src/index.ts:901-912]
  - adapters are created through createDatabaseAdapter defaults [packages/payload/src/database/createDatabaseAdapter.ts:24-62]
```

## TypeScript Type System Deep Dive

The repo treats TypeScript as a public contract system. The base config uses `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`, declaration output, and NodeNext module rules [tsconfig.base.json:2-24]. The path map points package imports at source files, which means reading an import such as `@payloadcms/ui` or `@payloadcms/next/views` should lead you to source exports rather than compiled package output [tsconfig.base.json:33-45].

Important patterns:

- Generic operations preserve collection and select information. `findOperation<TSlug, TSelect>` returns `PaginatedDocs<TransformCollectionWithSelect<TSlug, TSelect>>` [packages/payload/src/collections/operations/find.ts:60-65].
- Operation arguments use object types, not positional parameters. `findOperation` accepts a single `Arguments` object containing collection, depth, select, joins, where, and request values [packages/payload/src/collections/operations/find.ts:38-56].
- Form mutations are discriminated by `type`. `REPLACE_STATE`, `REMOVE`, `MODIFY_CONDITION`, `UPDATE`, and row actions make reducer code safer because action shape follows the `type` tag [packages/ui/src/forms/Form/types.ts:155-225].
- Context contracts expose behavior, not just data. The form context includes functions such as `getData`, `getDataByPath`, `dispatchFields`, `replaceState`, and row mutation helpers [packages/ui/src/forms/Form/types.ts:263-330].

## State Management Deep Dive: List Query State

The collection list view is like a CMS control room: the server brings the current shelf of documents, while the client keeps track of which filters, page, and sort order the editor is currently using.

`ListQueryProvider` owns the client state:

```tsx
const queryFromURL = useMemo<ListQuery>(
  () => sanitizeQuery(parseSearchParams(rawSearchParams)),
  [rawSearchParams],
) // URL search params become a sanitized ListQuery.

const [query, setQuery] = useState<ListQuery>(() => {
  if (modifySearchParams) return queryFromURL // Normal pages sync to the URL.
  return { limit: queryFromProps.limit, sort: queryFromProps.sort } // Drawers can use supplied query.
})

const refineListData = useCallback(async (incomingQuery: ListQuery, modified?: boolean) => {
  setModified(modified ?? true) // The UI can tell whether the query has changed.
  const newQuery = mergeQuery(query, incomingQuery, { defaults: { limit: queryFromProps.limit, sort: queryFromProps.sort } })
  if (modifySearchParams) startRouteTransition(() => router.replace(search)) // URL update triggers route refresh.
  else if (typeof onQueryChange === 'function') onQueryChange(newQuery) // Drawers report query changes upward.
  setQuery(newQuery)
}, [...])
```

Source: [packages/ui/src/providers/ListQuery/index.tsx:45-97].

The provider exposes data, handlers, and query metadata to children [packages/ui/src/providers/ListQuery/index.tsx:165-186]. The client list view reads that state with `useListQuery()` and uses it to render docs, grouped state, pagination, and empty states [packages/ui/src/views/List/index.tsx:86-122] [packages/ui/src/views/List/index.tsx:313-350].

## API Contract Map

REST collection endpoints:

- `GET /api/:collection` -> `findHandler` -> `findOperation` [packages/payload/src/collections/endpoints/index.ts:62-66] [packages/payload/src/collections/endpoints/find.ts:10-38].
- `POST /api/:collection` -> `createHandler` -> `createOperation` [packages/payload/src/collections/endpoints/index.ts:26-30] [packages/payload/src/collections/endpoints/create.ts:11-46].
- `PATCH /api/:collection` and `PATCH /api/:collection/:id` -> update handlers [packages/payload/src/collections/endpoints/index.ts:82-90].
- `DELETE /api/:collection` and `DELETE /api/:collection/:id` -> delete handlers [packages/payload/src/collections/endpoints/index.ts:31-40].
- Version and duplicate routes are default endpoints, not ad hoc custom routes [packages/payload/src/collections/endpoints/index.ts:47-80].

Request object contract:

- `createPayloadRequest` parses cookies, loads Payload, detects GraphQL, initializes i18n, parses query params with `qs`, sanitizes locale/fallback locale, attaches payload metadata, then executes auth strategies [packages/payload/src/utilities/createPayloadRequest.ts:33-64] [packages/payload/src/utilities/createPayloadRequest.ts:66-118] [packages/payload/src/utilities/createPayloadRequest.ts:120-137].
- `initReq` does similar work for admin server components using Next headers, local request creation, locale resolution, and access result calculation [packages/next/src/utilities/initReq.ts:31-116].

## Component Interaction Map

```text
RootPage
  -> RenderServerComponent(DefaultView)
    -> ListView/renderListView server function
      -> req.payload.find
      -> renderTable
      -> ListQueryProvider
        -> DefaultListView
          -> TableColumnsProvider
          -> SelectionProvider
          -> CollectionListHeader
          -> ListControls
          -> RelationshipProvider(Table)
          -> PageControls
```

Evidence: `RootPage` creates `RenderedView` through `RenderServerComponent` [packages/next/src/views/Root/index.tsx:276-324]. `ListView` calls `renderListView` [packages/next/src/views/List/index.tsx:563-566]. `renderListView` calls `req.payload.find` and `renderTable` [packages/next/src/views/List/index.tsx:328-368]. `DefaultListView` nests table columns, selection, list header, controls, relationship provider, and page controls [packages/ui/src/views/List/index.tsx:182-352].

## Full-Stack Feature Trace: Admin Collection List

1. The editor opens `/admin/collections/posts`. The generated page passes params/searchParams into `RootPage` [app/(payload)/admin/[[...segments]]/page.tsx:19-24].
2. `RootPage` builds `currentRoute`, detects collection routes, and finds the collection config by slug [packages/next/src/views/Root/index.tsx:64-95].
3. `RootPage` calls `initReq`, which loads Payload, runs auth strategies, creates a local request, resolves locale, and computes permissions [packages/next/src/views/Root/index.tsx:123-144] [packages/next/src/utilities/initReq.ts:47-116].
4. `RootPage` redirects if the user cannot access admin and the route is not public or custom [packages/next/src/views/Root/index.tsx:146-159].
5. `getRouteData` chooses the default list view for the route [packages/next/src/views/Root/index.tsx:176-193].
6. `renderListView` checks collection read permission and visible entity status [packages/next/src/views/List/index.tsx:126-132].
7. `renderListView` upserts list preferences and combines query preset, search, filters, base filters, trash constraints, and visible columns [packages/next/src/views/List/index.tsx:134-153] [packages/next/src/views/List/index.tsx:183-230] [packages/next/src/views/List/index.tsx:257-280].
8. `renderListView` calls `req.payload.find` with `overrideAccess: false`, request, user, locale, select, sort, trash, and where [packages/next/src/views/List/index.tsx:328-344].
9. Payload's `find` local method delegates into collection find operation through the Payload class API [packages/payload/src/index.ts:1385-1397].
10. `findOperation` runs before-operation hooks, resolves select, executes read access, sanitizes where/sort/joins, calls `payload.db.find`, adds lock data, and runs after-read hooks [packages/payload/src/collections/operations/find.ts:73-116] [packages/payload/src/collections/operations/find.ts:122-174] [packages/payload/src/collections/operations/find.ts:203-222] [packages/payload/src/collections/operations/find.ts:233-343].
11. `DefaultListView` receives prepared data/table through context and props, renders header, controls, hierarchy or table, empty state, and page controls [packages/ui/src/views/List/index.tsx:40-122] [packages/ui/src/views/List/index.tsx:182-352].
12. When the editor changes page/search/sort/where, `ListQueryProvider` merges query state and updates the URL with `router.replace`, causing the server route to refresh with new search params [packages/ui/src/providers/ListQuery/index.tsx:61-133].

## Diff Reading Exercise

Hypothetical change: "Add a `status` column to the collection list when drafts are enabled."

Read like an engineer:

1. Check whether server select already forces `_status`. It does when collection drafts are enabled [packages/next/src/views/List/index.tsx:277-280].
2. Check whether column preference transformation includes the new column and whether forced select fields remain intact [packages/next/src/views/List/index.tsx:136-153] [packages/next/src/views/List/index.tsx:248-258].
3. Check whether the client renders the server-provided `Table` rather than re-querying [packages/ui/src/views/List/index.tsx:68-86] [packages/ui/src/views/List/index.tsx:271-274].
4. Check whether query preference persistence changes the user's saved columns unexpectedly [packages/next/src/views/List/index.tsx:143-153].
5. Check whether read permissions for the `_status` field are respected through select and field permissions [packages/next/src/views/List/index.tsx:328-344] [packages/next/src/views/List/index.tsx:352-368].

## Non-Obvious Architectural Patterns

- Generated app files are stable adapters, not the place to implement feature logic. Their comments explicitly warn against modification [app/(payload)/api/[...slug]/route.ts:1-2] [app/(payload)/admin/[[...segments]]/page.tsx:1-2].
- The same collection operation supports REST, local API, and admin rendering because handlers and views delegate into operations rather than duplicate business logic [packages/payload/src/collections/endpoints/find.ts:16-30] [packages/next/src/views/List/index.tsx:328-344] [packages/payload/src/collections/operations/find.ts:60-65].
- Request objects carry domain context. `PayloadRequest` is not just a Fetch request; it gains `payload`, `i18n`, `locale`, `query`, `routeParams`, `payloadAPI`, data loader, and `user` [packages/payload/src/utilities/createPayloadRequest.ts:95-137].
- Client admin state is provider-heavy. `DefaultListView` uses providers for columns, selection, document selection, relationship context, and list query rather than passing every prop down manually [packages/ui/src/views/List/index.tsx:182-352].
- The form system treats field state as a reducer-backed data structure, with validation and submit using `contextRef` so async flows can read current state [packages/ui/src/forms/Form/index.tsx:164-177] [packages/ui/src/forms/Form/index.tsx:248-470].

## Mid-Level Socratic Checkpoint

1. Why is `req.payload.find` called with both `req` and `user` in list rendering?
2. What breaks if a list feature adds a visible column but forgets to update `select`?
3. How do URL search params become list query state?
4. Why does `handleEndpoints` inject collection/global route params?
5. Which layer should enforce read access: component, route handler, or operation?
6. How does `createPayloadRequest` make REST and GraphQL distinguishable?
7. Why does `Form` keep refs for background processing and modified state?
8. How would you prove a query bug is client-side rather than operation-side?

### How To Self-Grade

Strong answers cite `overrideAccess: false`, `req`, and `user` in list data reads [packages/next/src/views/List/index.tsx:328-344], forced selects and column preferences [packages/next/src/views/List/index.tsx:248-280], `parseSearchParams` and `refineListData` [packages/ui/src/providers/ListQuery/index.tsx:45-97], route param injection in `handleEndpoints` [packages/payload/src/utilities/handleEndpoints.ts:229-236], operation-level access [packages/payload/src/collections/operations/find.ts:122-142], `payloadAPI` assignment [packages/payload/src/utilities/createPayloadRequest.ts:46-53] [packages/payload/src/utilities/createPayloadRequest.ts:95-107], form refs [packages/ui/src/forms/Form/index.tsx:121-177], and a debugging split between provider state and `findOperation` inputs [packages/ui/src/providers/ListQuery/index.tsx:165-186] [packages/payload/src/collections/operations/find.ts:80-99].
