# Junior Engineer Guide

## Local Setup And Run

This repo uses Node `v24.15.0` and pnpm `10.27.0` [`.node-version`:1-1] [package.json:242-242]. Install dependencies with `pnpm install`, build core packages with `pnpm run build:core`, and start the default dev server with `pnpm run dev` [CLAUDE.md:33-38] [package.json:21-22] [package.json:76-83]. The default dev server runs `tsx ./test/dev.ts`, chooses `_community` when no suite is passed, runs initialization, finds an open port starting at `3000`, and boots Next against the selected test root [package.json:76-83] [test/dev.ts:34-50] [test/dev.ts:76-87] [test/dev.ts:105-137].

Environment:

- `.env.example` defaults `PAYLOAD_DATABASE=mongodb` and documents optional `MONGODB_URL`, `POSTGRES_URL`, and `POSTGRES_REPLICA_URL` [`.env.example`:1-22].
- Docker helpers exist through `pnpm docker:start`, `pnpm docker:clean`, and `pnpm docker:test` [package.json:85-87].
- Dev auto-login uses `dev@payloadcms.com`; the seeded password is `test` [test/buildConfigWithDefaults.ts:160-167] [test/credentials.ts:1-5].
- The `_community` dev config seeds a `users` document and a `posts` document on init [test/_community/config.ts:27-42].

Reconstructed setup:

```bash
pnpm install
pnpm docker:start
pnpm run build:core
pnpm run dev
```

For Postgres-oriented work, use:

```bash
pnpm docker:start
pnpm run dev:postgres
```

That command sets `PAYLOAD_DATABASE=postgres` before running the same dev script [package.json:81-81].

## Folder Orientation

- `app/`: generated Next routes for the local dev/test app. The admin page and REST route both warn that they are generated [app/(payload)/admin/[[...segments]]/page.tsx:1-8] [app/(payload)/api/[...slug]/route.ts:1-10].
- `packages/payload/src`: core CMS logic, including collections, config, auth, database, fields, uploads, versions, queues, and utilities [CLAUDE.md:8-31].
- `packages/ui/src`: admin UI components, providers, hooks, forms, elements, views, graphics, and styling [CLAUDE.md:8-10] [packages/ui/src/views/List/index.tsx:10-36].
- `packages/next/src`: Next integration, routes, layouts, templates, utilities, and server-rendered admin views [CLAUDE.md:10-11] [packages/next/src/views/Root/index.tsx:22-30].
- `packages/db-*`: database adapters for MongoDB, Postgres, SQLite, Vercel Postgres, and D1 SQLite [CLAUDE.md:11-13].
- `test/`: feature-oriented configs and test suites, with `_community` as the default dev suite [CLAUDE.md:25-26] [test/dev.ts:34-50].

## One Level Deeper: Important Frontend Folders

- `packages/ui/src/views`: client-facing admin page pieces such as `DefaultListView`, `DefaultEditView`, and hierarchy views [packages/ui/src/views/List/index.tsx:40-40] [packages/ui/src/views/Edit/index.tsx:57-57].
- `packages/ui/src/forms`: form state, validation, submit, field hooks, row labels, conditional rendering, and field rendering [packages/ui/src/forms/Form/index.tsx:42-57] [packages/ui/src/forms/useField/index.tsx:17-25].
- `packages/ui/src/providers`: shared client state such as `ListQuery`, config, auth, document info, selection, route transitions, upload controls, and translations [packages/ui/src/views/List/index.tsx:24-31] [packages/ui/src/providers/ListQuery/index.tsx:1-18].

## One Level Deeper: Important Backend Folders

- `packages/payload/src/collections`: collection config defaults, REST endpoints, local operations, and field/hook orchestration [packages/payload/src/collections/config/defaults.ts:57-115] [packages/payload/src/collections/endpoints/index.ts:19-93].
- `packages/payload/src/auth`: auth strategy execution and access checks [packages/payload/src/auth/executeAuthStrategies.ts:5-38] [packages/payload/src/auth/executeAccess.ts:13-42].
- `packages/payload/src/database`: adapter contracts, query sanitation helpers, migrations, and adapter factory defaults [packages/payload/src/database/createDatabaseAdapter.ts:24-62] [packages/payload/src/collections/operations/find.ts:18-23].

## Frontend Entry Point Walkthrough

```tsx
/* app/(payload)/admin/[[...segments]]/page.tsx */
import config from '@payload-config' // Loads the selected Payload config through the tsconfig alias [tsconfig.base.json:33-36]
import { generatePageMetadata, RootPage } from '@payloadcms/next/views' // Next integration owns admin rendering.

export const generateMetadata = ({ params, searchParams }: Args): Promise<Metadata> =>
  generatePageMetadata({ config, params, searchParams }) // Metadata follows the same route inputs as the page.

const Page = ({ params, searchParams }: Args) =>
  RootPage({ config, importMap, params, searchParams }) // The generated file delegates. RootPage does the real routing.
```

Source: [app/(payload)/admin/[[...segments]]/page.tsx:3-24].

`RootPage` then awaits config, reads route segments, identifies collection/global routes, initializes the request, redirects unauthorized users, chooses view data, renders server/client components, and wraps the output in a default or minimal template [packages/next/src/views/Root/index.tsx:39-69] [packages/next/src/views/Root/index.tsx:117-159] [packages/next/src/views/Root/index.tsx:176-193] [packages/next/src/views/Root/index.tsx:276-359].

## Backend Entry Point Walkthrough

```ts
/* app/(payload)/api/[...slug]/route.ts */
import config from '@payload-config' // Same config alias as the admin route.
import { REST_DELETE, REST_GET, REST_OPTIONS, REST_PATCH, REST_POST } from '@payloadcms/next/routes'

export const GET = REST_GET(config) // Builds a Fetch Request handler for GET.
export const POST = REST_POST(config) // Builds a Fetch Request handler for POST.
export const DELETE = REST_DELETE(config) // Delete uses the same builder.
export const PATCH = REST_PATCH(config) // Patch uses the same builder.
export const OPTIONS = REST_OPTIONS(config) // CORS preflight is handled by the route layer.
```

Source: [app/(payload)/api/[...slug]/route.ts:3-10].

`packages/next/src/routes/rest/index.ts` awaits config, injects an `/og` endpoint if needed, formats the API path, then calls `handleEndpoints` [packages/next/src/routes/rest/index.ts:16-45].

## TypeScript Orientation

- The repo uses strict TypeScript and NodeNext module resolution [tsconfig.base.json:2-13].
- Path aliases make package imports point at source, for example `@payloadcms/ui`, `@payloadcms/next/*`, and `@payload-config` [tsconfig.base.json:33-45].
- Many functions use object parameters. `createPayloadRequest` accepts a named object with `config`, `request`, optional `params`, and optional `payloadInstanceCacheKey` [packages/payload/src/utilities/createPayloadRequest.ts:16-32].
- Payload types often connect runtime config to data shape. `findOperation` is generic over `TSlug` and `TSelect`, returning `PaginatedDocs<TransformCollectionWithSelect<TSlug, TSelect>>` [packages/payload/src/collections/operations/find.ts:60-65].
- Form action types are discriminated unions. `UPDATE`, `REPLACE_STATE`, `ADD_ROW`, and related actions each include a `type` field [packages/ui/src/forms/Form/types.ts:155-181] [packages/ui/src/forms/Form/types.ts:194-207].

## React Component Anatomy 1: Simple Account Icon

```tsx
export const Account = () => {
  const { config: { admin: { avatar, routes: { account: accountRoute } }, routes: { admin: adminRoute } } } = useConfig()
  // Reads global admin config from context, so this component does not receive route props.

  const { user } = useAuth() // Auth provider owns the current user.
  const pathname = usePathname() // Next navigation tells us the current admin URL.
  const isOnAccountPage = pathname === formatAdminURL({ adminRoute, path: accountRoute })
  // formatAdminURL keeps route construction consistent with the rest of the app.

  if (!user?.email || avatar === 'default') {
    return <DefaultAccountIcon active={isOnAccountPage} /> // Fallback when no email or default avatar mode.
  }
  if (avatar === 'gravatar') {
    return <GravatarAccountIcon /> // Gravatar only makes sense when a user email exists.
  }
}
```

Source: [packages/ui/src/graphics/Account/index.tsx:11-32].

## React Component Anatomy 2: Tooltip With Position Sensing

```tsx
const [show, setShow] = React.useState(showFromProps)
const [position, setPosition] = React.useState<'bottom' | 'left' | 'right' | 'top'>('top')
// UI state is local because tooltip visibility and position are display concerns.

const [ref, intersectionEntry] = useIntersect({ root: boundingRef?.current || null, rootMargin: '-145px 0px 0px 100px', threshold: 0 }, staticPositioning)
// The hidden observer element tells the real tooltip whether it has room above.

useEffect(() => {
  let timerID: NodeJS.Timeout
  if (delay && showFromProps) {
    timerID = setTimeout(() => setShow(showFromProps), delay) // Delay only applies while showing.
  } else {
    setShow(showFromProps) // Hide immediately.
  }
  return () => { if (timerID) clearTimeout(timerID) } // Avoid stale timers after unmount.
}, [showFromProps, delay])
```

Source: [packages/ui/src/elements/Tooltip/index.tsx:41-89].

## React Component Anatomy 3: Default List View

```tsx
export function DefaultListView(props: ListViewClientProps) {
  const { collectionSlug, columnState, Table: InitialTable, hierarchyData, viewType } = props
  // The server list renderer gives the client component a prepared table and data context.

  const [Table] = useControllableState(InitialTable)
  const { data, isGroupingBy } = useListQuery()
  const collectionConfig = getEntityConfig({ collectionSlug })
  // Collection config plus ListQuery data decide what controls and table state appear.

  const docs = React.useMemo(() => {
    if (isUploadCollection) {
      return data.docs.map((doc) => ({ ...doc, filesize: formatFilesize(doc.filesize) }))
      // Upload collections decorate file size for display.
    }
    return data?.docs
  }, [data?.docs, isUploadCollection])
}
```

Source: [packages/ui/src/views/List/index.tsx:40-122].

## Backend Route Anatomy 1: Collection Find Handler

```ts
export const findHandler: PayloadHandler = async (req) => {
  const collection = getRequestCollection(req) // handleEndpoints put the collection into route params.

  const { depth, draft, joins, limit, page, pagination, populate, select, sort, trash, where } =
    parseParams(req.query) // Query string values become typed-ish operation arguments.

  const result = await findOperation({ collection, depth, draft, joins, limit, page, pagination, populate, req, select, sort, trash, where })
  // The handler is thin. The operation owns access, validation, hooks, and DB work.

  return Response.json(result, { headers: headersWithCors({ headers: new Headers(), req }), status: httpStatus.OK })
}
```

Source: [packages/payload/src/collections/endpoints/find.ts:10-38].

## Backend Route Anatomy 2: Collection Create Handler

```ts
export const createHandler: PayloadHandler = async (req) => {
  const collection = getRequestCollection(req)
  const { autosave, depth, draft, populate, publishAllLocales, select } = parseParams(req.query)
  // The handler reads behavior flags from query params and data from req.data.

  const doc = await createOperation({ autosave, collection, data: req.data!, depth, draft, populate, publishAllLocales, req, select })
  // createOperation handles access, hooks, uploads, auth user creation, versions, and afterRead.

  return Response.json({ doc, message: req.t('general:successfullyCreated', { label: getTranslation(collection.config.labels.singular, req.i18n) }) }, { status: httpStatus.CREATED })
}
```

Source: [packages/payload/src/collections/endpoints/create.ts:11-46].

## Backend Route Anatomy 3: Endpoint Dispatcher

```ts
const endpoint = endpoints?.find((endpoint) => {
  if (endpoint.method !== req.method?.toLowerCase()) return false // Method must match first.
  const pathMatchFn = match(endpoint.path, { decode: decodeURIComponent })
  const matchResult = pathMatchFn(adjustedPathname) // Then the adjusted path must match.
  if (!matchResult) return false
  req.routeParams = matchResult.params as Record<string, unknown> // Route params become request context.
  if (collection) req.routeParams.collection = collection.config.slug // Collection slug is injected for downstream handlers.
  return true
})
```

Source: [packages/payload/src/utilities/handleEndpoints.ts:215-239].

## Domain Glossary

- Payload: the CMS runtime object whose methods delegate to local operations and whose `db` adapter is initialized during startup [packages/payload/src/index.ts:461-468] [packages/payload/src/index.ts:901-912].
- Collection: a configurable document type with fields, admin behavior, access, endpoints, hooks, timestamps, upload settings, and versions [packages/payload/src/collections/config/defaults.ts:57-115].
- Document: a stored record in a collection; list reads return paginated docs from `payload.db.find` [packages/payload/src/collections/operations/find.ts:152-222].
- Global: singleton-like content area handled separately from collections by `handleEndpoints` and `RootPage` [packages/payload/src/utilities/handleEndpoints.ts:158-193] [packages/next/src/views/Root/index.tsx:72-115].
- Admin route: the UI route prefix configured in Payload and used by `RootPage` to format current routes [packages/next/src/views/Root/index.tsx:56-69].
- API route: the REST route prefix used by `handleEndpoints` to verify and strip API paths [packages/payload/src/utilities/handleEndpoints.ts:145-157].
- Field: a config-driven unit of document data; form fields become `FormState` and field actions update paths [packages/ui/src/forms/Form/types.ts:144-181].
- Access: a function that returns true, false, or constraints; false throws unless errors are disabled [packages/payload/src/auth/executeAccess.ts:13-42].
- Hook: a configured function run around operations such as before/after validate, change, read, and operation [packages/payload/src/collections/config/defaults.ts:87-106] [packages/payload/src/collections/operations/create.ts:178-244].
- Version: saved document history created during create/update when collection versions are enabled [packages/payload/src/collections/operations/create.ts:330-346].
- Query preset: saved list query preference used by list rendering when configured [packages/next/src/views/List/index.tsx:155-187].
- Import map: admin component map generated and passed into RootPage rendering [app/(payload)/admin/[[...segments]]/page.tsx:8-23] [packages/payload/src/index.ts:1084-1092].

## Junior Socratic Checkpoint

1. Why is `app/(payload)/api/[...slug]/route.ts` short?
2. What does `RootPage` do after reading route segments?
3. Where does the list view get its documents?
4. What is the difference between auth and access?
5. Why does `DefaultListView` need both `props` and `useListQuery()`?
6. What happens when form validation fails before submit?
7. Where is the default dev user created?

### How To Self-Grade

Strong answers should mention generated delegation [app/(payload)/api/[...slug]/route.ts:1-10], route resolution and permission redirects [packages/next/src/views/Root/index.tsx:64-159], `req.payload.find` in list rendering [packages/next/src/views/List/index.tsx:328-344], auth strategy execution versus access checks [packages/payload/src/auth/executeAuthStrategies.ts:5-38] [packages/payload/src/auth/executeAccess.ts:13-42], client list composition [packages/ui/src/views/List/index.tsx:40-122], validation replacement of form state [packages/ui/src/forms/Form/index.tsx:321-360], and `_community` seeding [test/_community/config.ts:27-42].
