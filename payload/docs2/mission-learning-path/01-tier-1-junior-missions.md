# Tier 1 Junior Missions

### Mission 1: The App's Heartbeat
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Identify how the generated app hands control to Payload packages.
**The Concept:** Entry points are the doors of the CMS building. In this repo, the doors are tiny because the real machinery lives in packages.
**Design Intent Before You Read the Code:** `app/(payload)/admin/[[...segments]]/page.tsx` owns admin page handoff, and `app/(payload)/api/[...slug]/route.ts` owns REST method handoff. Generated files should stay thin because they can be rewritten.
**Find It In The Code:** Open `app/(payload)/admin/[[...segments]]/page.tsx` lines 1-24 and `app/(payload)/api/[...slug]/route.ts` lines 1-10.

```tsx
import config from '@payload-config' // The selected Payload config enters through a tsconfig alias.
import { generatePageMetadata, RootPage } from '@payloadcms/next/views' // The Next package owns admin rendering.

export const generateMetadata = ({ params, searchParams }: Args): Promise<Metadata> =>
  generatePageMetadata({ config, params, searchParams }) // Metadata delegates with the same route inputs.

const Page = ({ params, searchParams }: Args) =>
  RootPage({ config, importMap, params, searchParams }) // RootPage is the real admin router.
```

Source: [app/(payload)/admin/[[...segments]]/page.tsx:3-24].

```ts
export const GET = REST_GET(config) // GET /api/* goes through the Next REST adapter.
export const POST = REST_POST(config) // POST does too.
export const DELETE = REST_DELETE(config) // The generated file does not implement delete logic.
export const PATCH = REST_PATCH(config) // Patch logic lives downstream.
export const OPTIONS = REST_OPTIONS(config) // Preflight is also delegated.
```

Source: [app/(payload)/api/[...slug]/route.ts:6-10].
**The Aha Moment:** Generated routes are handoff points, not feature owners.
**Socratic Checkpoint:** 5 questions. Why are generated files short? Which package owns admin rendering? Which package owns REST route handling? Why should you avoid editing these files directly? What line proves the admin page passes `importMap`?

How to self-grade: Strong answers cite generated warnings [app/(payload)/admin/[[...segments]]/page.tsx:1-2], `RootPage` import/call [app/(payload)/admin/[[...segments]]/page.tsx:5-24], REST method exports [app/(payload)/api/[...slug]/route.ts:3-10], and the generated warning in the API file [app/(payload)/api/[...slug]/route.ts:1-2].
**Connects To:** Mission 2, because once you know the doors, you need the building map.

### Mission 2: The Folder Mental Map
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Map the repo into ownership zones.
**The Concept:** A CMS monorepo is like an admin dashboard with many tabs: each package owns a different kind of work.
**Design Intent Before You Read the Code:** `packages/payload` owns core CMS behavior, `packages/ui` owns admin UI, `packages/next` owns Next integration, `packages/db-*` own storage, and `test` owns feature configs and test suites.
**Find It In The Code:** Open `CLAUDE.md` lines 5-31, `pnpm-workspace.yaml` lines 1-13, and `package.json` lines 1-10.

```md
- `packages/payload` - Core Payload package containing the main CMS logic
- `packages/ui` - Admin UI components (React Server Components)
- `packages/next` - Next.js integration layer
- `packages/db-*` - Database adapters
```

Source: [CLAUDE.md:8-13].

```yaml
packages:
  - 'packages/*' # Publishable and internal packages.
  - 'tools/*'    # Monorepo tooling.
  - 'test'       # Test suite package.
```

Source: [pnpm-workspace.yaml:1-4].
**The Aha Moment:** The repo is easier to read when you assign each folder a job before opening files.
**Socratic Checkpoint:** 5 questions. Which folder owns admin UI? Which folder owns collection operations? Which workspace entries are included beyond packages? Why does this matter for imports? Where do default dev configs live?

How to self-grade: Strong answers cite package ownership [CLAUDE.md:8-31], workspace entries [pnpm-workspace.yaml:1-8], and the default suite behavior in `test/dev.ts` [test/dev.ts:34-50].
**Connects To:** Mission 3 and Mission 4, because file ownership makes types and components easier to read.

### Mission 3: TypeScript Is a Contract
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Learn how this repo uses TypeScript to protect runtime behavior.
**The Concept:** Types are the schema labels on the CMS shelves. They tell you what kind of document can sit where.
**Design Intent Before You Read the Code:** The root TypeScript config enforces strictness and source-level package aliases. Operations use generics and object parameters to keep collection-specific types connected to return values.
**Find It In The Code:** Open `tsconfig.base.json` lines 2-95 and `packages/payload/src/collections/operations/find.ts` lines 38-65.

```json
"strict": true,                 // Treat uncertainty as a compile-time problem.
"noUncheckedIndexedAccess": true, // Index lookups must handle missing values.
"module": "NodeNext",           // Package imports follow Node ESM rules.
"paths": {
  "@payload-config": ["./test/_community/config.ts"],
  "@payloadcms/ui": ["./packages/ui/src/exports/client/index.ts"]
}
```

Source: [tsconfig.base.json:2-45].

```ts
export type Arguments = {
  collection: Collection // The operation must know which collection config it is reading.
  req?: PayloadRequest   // Request context carries user, locale, payload, and query data.
  where?: Where          // Query constraints are explicit input.
} & Pick<FindOptions<string, SelectType>, 'select'>

export const findOperation = async <TSlug extends CollectionSlug, TSelect extends SelectFromCollectionSlug<TSlug>>(
  incomingArgs: Arguments,
): Promise<PaginatedDocs<TransformCollectionWithSelect<TSlug, TSelect>>> => { /* ... */ }
```

Source: [packages/payload/src/collections/operations/find.ts:38-65].
**The Aha Moment:** Types connect config, query inputs, and returned document shapes.
**Socratic Checkpoint:** 5 questions. What strict option catches missing index values? Why does `findOperation` use generics? Why does the operation accept an object? What does `@payload-config` point to? What risk appears when a hook uses `any`?

How to self-grade: Strong answers cite strict options [tsconfig.base.json:2-7], path aliases [tsconfig.base.json:33-45], and `findOperation` generic return type [packages/payload/src/collections/operations/find.ts:60-65].
**Connects To:** Mission 6, because props are also typed contracts.

### Mission 4: Your First React Component
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Read a simple admin UI component without getting lost.
**The Concept:** A component is a small display rule: given config and auth state, choose what to show.
**Design Intent Before You Read the Code:** `Account` reads config and auth from providers, computes whether the current page is the account page, then renders either default or Gravatar icon.
**Find It In The Code:** Open `packages/ui/src/graphics/Account/index.tsx` lines 1-32.

```tsx
const { config: { admin: { avatar, routes: { account: accountRoute } }, routes: { admin: adminRoute } } } = useConfig()
// Config provider supplies admin routes and avatar mode.

const { user } = useAuth() // Auth provider supplies current user.
const pathname = usePathname() // Next supplies current browser route.
const isOnAccountPage = pathname === formatAdminURL({ adminRoute, path: accountRoute })
// URL formatting is centralized instead of string-concatenated.

if (!user?.email || avatar === 'default') return <DefaultAccountIcon active={isOnAccountPage} />
if (avatar === 'gravatar') return <GravatarAccountIcon />
```

Source: [packages/ui/src/graphics/Account/index.tsx:11-32].
**The Aha Moment:** Even tiny components reveal provider ownership and route formatting conventions.
**Socratic Checkpoint:** 5 questions. Which providers does `Account` use? Why use `formatAdminURL`? What happens without `user.email`? What prop is passed to the default icon? Why is this a client component?

How to self-grade: Strong answers cite `'use client'` [packages/ui/src/graphics/Account/index.tsx:1-1], provider calls [packages/ui/src/graphics/Account/index.tsx:6-23], and render branches [packages/ui/src/graphics/Account/index.tsx:26-31].
**Connects To:** Mission 6, because props and provider values form contracts.

### Mission 5: Your First Node.js Route
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Read a simple REST handler and identify what it delegates.
**The Concept:** A route handler is the receiving desk: it checks the request envelope, then hands real work to operations.
**Design Intent Before You Read the Code:** `findHandler` is intentionally thin. It gets the collection, parses query params, calls `findOperation`, and returns JSON with CORS headers.
**Find It In The Code:** Open `packages/payload/src/collections/endpoints/find.ts` lines 1-38.

```ts
const collection = getRequestCollection(req) // The dispatcher already matched the collection slug.

const { depth, draft, joins, limit, page, pagination, populate, select, sort, trash, where } =
  parseParams(req.query) // Convert query string values into operation arguments.

const result = await findOperation({ collection, depth, draft, joins, limit, page, pagination, populate, req, select, sort, trash, where })
// Business rules live in findOperation, not the handler.

return Response.json(result, { headers: headersWithCors({ headers: new Headers(), req }), status: httpStatus.OK })
// Response construction includes CORS.
```

Source: [packages/payload/src/collections/endpoints/find.ts:10-38].
**The Aha Moment:** Thin handlers make operations reusable by REST, admin, and local APIs.
**Socratic Checkpoint:** 5 questions. Where does collection come from? Why parse params before operation? Which file owns access checks? Why include CORS headers? What would be wrong with querying the DB directly here?

How to self-grade: Strong answers cite route param matching in `handleEndpoints` [packages/payload/src/utilities/handleEndpoints.ts:215-239], handler delegation [packages/payload/src/collections/endpoints/find.ts:16-30], and access in `findOperation` [packages/payload/src/collections/operations/find.ts:122-142].
**Connects To:** Mission 12, because handlers are part of the full API contract.

### Mission 6: Props Are a Typed Contract
**Tier:** Junior
**Time Estimate:** 45 minutes
**Goal:** Understand how component props and context values define legal UI behavior.
**The Concept:** Props are like collection field definitions: they say what data a UI component can count on.
**Design Intent Before You Read the Code:** `DefaultListView` receives server-prepared props, then combines them with client context from providers.
**Find It In The Code:** Open `packages/ui/src/views/List/index.tsx` lines 1-122.

```tsx
export function DefaultListView(props: ListViewClientProps) {
  const { collectionSlug, columnState, Table: InitialTable, hierarchyData, viewType } = props
  // Props come from the server-rendered list view.

  const [Table] = useControllableState(InitialTable) // Keeps server-provided table controllable.
  const { data, isGroupingBy } = useListQuery() // Data comes from ListQueryProvider context.
  const collectionConfig = getEntityConfig({ collectionSlug }) // Config comes from ConfigProvider.

  const docs = React.useMemo(() => {
    if (isUploadCollection) return data.docs.map((doc) => ({ ...doc, filesize: formatFilesize(doc.filesize) }))
    return data?.docs
  }, [data?.docs, isUploadCollection])
}
```

Source: [packages/ui/src/views/List/index.tsx:40-122].
**The Aha Moment:** A component can receive server props and still depend on client providers for live state.
**Socratic Checkpoint:** 5 questions. Which props are destructured? Which context supplies `data`? Why memoize docs? What special case exists for upload collections? Why is `Table` passed as a prop?

How to self-grade: Strong answers cite prop destructuring [packages/ui/src/views/List/index.tsx:40-66], context use [packages/ui/src/views/List/index.tsx:70-91], and upload mapping [packages/ui/src/views/List/index.tsx:111-122].
**Connects To:** Mission 9, because list state needs a home.

### Mission 7: Following Data Into the App
**Tier:** Junior
**Time Estimate:** 45 minutes
**Goal:** Trace default dev data from config into the admin.
**The Concept:** Seed data is the sample document placed on the CMS shelf so you can see the shelf working.
**Design Intent Before You Read the Code:** The default dev suite config creates a user and a post during `onInit`; the dev script picks `_community` by default.
**Find It In The Code:** Open `test/dev.ts` lines 34-50 and `test/_community/config.ts` lines 14-46.

```ts
const { _: [_testSuiteArg = '_community'] } = minimist(process.argv.slice(2))
// No dev argument means the _community suite is selected.

if (!testSuiteArg || !fs.existsSync(path.resolve(dirname, testSuiteArg))) {
  process.exit(0) // Invalid suites stop before booting Next.
}
```

Source: [test/dev.ts:34-50].

```ts
onInit: async (payload) => {
  await payload.create({ collection: 'users', data: { email: devUser.email, password: devUser.password } })
  // Creates the auto-login dev user.

  await payload.create({ collection: postsSlug, data: { title: 'example post' } })
  // Creates the sample post visible in collection list reads.
}
```

Source: [test/_community/config.ts:27-42].
**The Aha Moment:** The default app is test-suite-driven, and seed data enters through Payload local APIs.
**Socratic Checkpoint:** 5 questions. What suite is selected by default? What collection gets the sample post? Which function creates the dev user? Where is the password defined? Why use `payload.create` instead of direct DB writes?

How to self-grade: Strong answers cite default suite selection [test/dev.ts:34-50], seed creation [test/_community/config.ts:27-42], credentials [test/credentials.ts:1-5], and local API create method [packages/payload/src/index.ts:456-465].
**Connects To:** Mission 14, because seeded posts become useful when tracing list reads.

### Mission 8: Navigation Is the App's Skeleton
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Understand how route segments become admin views.
**The Concept:** Navigation is the skeleton of the CMS admin: segments decide whether you are viewing a collection, global, document, or special page.
**Design Intent Before You Read the Code:** `RootPage` converts route segments into `collectionConfig` or `globalConfig`, then uses route data to choose a view.
**Find It In The Code:** Open `packages/next/src/views/Root/index.tsx` lines 64-119 and 176-193.

```tsx
const currentRoute = formatAdminURL({ adminRoute, path: Array.isArray(params.segments) ? `/${params.segments.join('/')}` : null })
// Convert route segments into a normalized admin URL.

const isCollectionRoute = segments[0] === 'collections'
const isGlobalRoute = segments[0] === 'globals'
// First segment decides the route family.

if (isCollectionRoute && segments[1]) {
  collectionConfig = config.collections.find(({ slug }) => slug === segments[1])
}
// Second segment identifies the collection slug.
```

Source: [packages/next/src/views/Root/index.tsx:64-119].

```tsx
const { DefaultView, routeParams, templateType, viewType } = getRouteData({ adminRoute, collectionConfig, globalConfig, payload, searchParams, segments })
// Route data chooses the actual view component and template mode.
```

Source: [packages/next/src/views/Root/index.tsx:176-193].
**The Aha Moment:** Admin navigation is data-driven by route segments and config, not hardcoded pages.
**Socratic Checkpoint:** 5 questions. Which segment indicates a collection route? What happens when a collection slug is missing? What function chooses `DefaultView`? Where are route params assigned to `req`? Why use `formatAdminURL`?

How to self-grade: Strong answers cite route parsing [packages/next/src/views/Root/index.tsx:64-95], not-found handling [packages/next/src/views/Root/index.tsx:117-119], route data [packages/next/src/views/Root/index.tsx:176-195], and URL formatting [packages/next/src/views/Root/index.tsx:66-69].
**Connects To:** Mission 14, because full feature traces start with route resolution.
