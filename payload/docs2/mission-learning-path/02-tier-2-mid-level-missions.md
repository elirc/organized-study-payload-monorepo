# Tier 2 Mid-Level Missions

### Mission 9: State Has a Home and a Reason
**Tier:** Mid-Level
**Time Estimate:** 50 minutes
**Goal:** Explain why list query state lives in a provider.
**The Concept:** A CMS list page is a control panel: search, sort, filters, and page number must update together.
**Design Intent Before You Read the Code:** `ListQueryProvider` owns query state because many child controls need to read or mutate it without prop drilling.
**Find It In The Code:** Open `packages/ui/src/providers/ListQuery/index.tsx` lines 20-186.

```tsx
const [modified, setModified] = useState(false) // Tracks whether current query differs from baseline.
const queryFromURL = useMemo<ListQuery>(() => sanitizeQuery(parseSearchParams(rawSearchParams)), [rawSearchParams])
// URL is parsed once per search-param change.

const [query, setQuery] = useState<ListQuery>(() => {
  if (modifySearchParams) return queryFromURL
  return { limit: queryFromProps.limit, sort: queryFromProps.sort }
})
// Normal list pages use URL state; drawers can use prop-driven state.
```

Source: [packages/ui/src/providers/ListQuery/index.tsx:20-59].

```tsx
const handleSearchChange = useCallback(async (arg: string) => {
  const search = arg === '' ? undefined : arg
  await refineListData({ search }) // Search is just another query refinement.
}, [refineListData])
```

Source: [packages/ui/src/providers/ListQuery/index.tsx:113-119].
**The Aha Moment:** State belongs where all controls can share one source of truth.
**Socratic Checkpoint:** 5 questions. Why store `modified`? Why parse URL params? When does it call `router.replace`? What handlers does the provider expose? What would prop drilling look like here?

How to self-grade: Strong answers cite provider initialization [packages/ui/src/providers/ListQuery/index.tsx:20-59], `refineListData` [packages/ui/src/providers/ListQuery/index.tsx:61-97], handlers [packages/ui/src/providers/ListQuery/index.tsx:99-133], and context value [packages/ui/src/providers/ListQuery/index.tsx:165-186].
**Connects To:** Mission 11 and Mission 14, because side effects and feature traces depend on state ownership.

### Mission 10: The Custom Hook Ecosystem
**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** Compare a data-fetching hook with a field-state hook.
**The Concept:** Hooks are reusable admin instruments: some fetch data, others bind a field to the form engine.
**Design Intent Before You Read the Code:** `usePayloadAPI` handles request effects; `useField` binds a UI field to form state, validation, and modified tracking.
**Find It In The Code:** Open `packages/ui/src/hooks/usePayloadAPI.ts` lines 29-110 and `packages/ui/src/forms/useField/index.tsx` lines 27-180.

```tsx
const [data, setData] = useState(initialData || {})
const [params, setParams] = useState(initialParams)
const [isLoading, setIsLoading] = useState(!initialData)
// usePayloadAPI owns fetch lifecycle state.

const response = await requests.get(`${url}${search}`, { headers: { 'Accept-Language': i18n.language }, signal: abortController.signal })
// Requests include language and abort support.
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:29-79].

```tsx
const dispatchField = useFormFields(([_, dispatch]) => dispatch)
const field = useFormFields(([fields]) => (fields && fields?.[path]) || null)
// useField reads and writes one path in the reducer-backed form state.

const setValue = useCallback((e, disableModifyingForm = false) => {
  const val = isEvent ? e.target.value : e
  dispatchField({ type: 'UPDATE', path, value: val })
  if (!disableModifyingForm) setModified(true)
}, [...])
```

Source: [packages/ui/src/forms/useField/index.tsx:49-96].
**The Aha Moment:** Custom hooks are not all the same; each owns a specific kind of state boundary.
**Socratic Checkpoint:** 5 questions. What lifecycle state does `usePayloadAPI` expose? Why abort fetches? What form contexts does `useField` read? Why does `setValue` mark the form modified? Where does validation run?

How to self-grade: Strong answers cite hook result shape [packages/ui/src/hooks/usePayloadAPI.ts:11-27], fetch effect [packages/ui/src/hooks/usePayloadAPI.ts:50-101], form context reads [packages/ui/src/forms/useField/index.tsx:17-56], and throttled validation [packages/ui/src/forms/useField/index.tsx:134-180].
**Connects To:** Mission 17, because hooks hide TypeScript and lifecycle complexity.

### Mission 11: Side Effects Are Promises to the System
**Tier:** Mid-Level
**Time Estimate:** 55 minutes
**Goal:** Trace client effects and cleanup.
**The Concept:** A side effect is a promise that the component will clean up after itself, like closing an editor drawer when the route changes.
**Design Intent Before You Read the Code:** `usePayloadAPI` aborts fetches, `Tooltip` clears timers, and `ListQueryProvider` updates browser history carefully.
**Find It In The Code:** Open `packages/ui/src/hooks/usePayloadAPI.ts` lines 50-101, `packages/ui/src/elements/Tooltip/index.tsx` lines 65-89, and `packages/ui/src/providers/ListQuery/index.tsx` lines 135-163.

```tsx
const abortController = new AbortController()
// Every fetch gets a controller.

return () => {
  abortController.abort() // Cleanup stops stale responses from updating state.
}
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:57-101].

```tsx
timerID = setTimeout(() => setShow(showFromProps), delay)
return () => { if (timerID) clearTimeout(timerID) }
// Timer effects must clear their timer.
```

Source: [packages/ui/src/elements/Tooltip/index.tsx:65-82].

```tsx
window.history.replaceState(null, '', search)
// Sync server-provided query props to the URL without forcing a route refresh.
```

Source: [packages/ui/src/providers/ListQuery/index.tsx:135-163].
**The Aha Moment:** Effects should leave the app no dirtier than they found it.
**Socratic Checkpoint:** 5 questions. Why abort fetches? Why clear timers? Why avoid `router.replace` in `syncPropsToURL`? How can an effect create a stale state bug? What dependency array would you inspect first?

How to self-grade: Strong answers cite abort cleanup [packages/ui/src/hooks/usePayloadAPI.ts:94-101], timer cleanup [packages/ui/src/elements/Tooltip/index.tsx:77-82], and the no-rerender comment in URL sync [packages/ui/src/providers/ListQuery/index.tsx:150-154].
**Connects To:** Mission 19, because many bugs are side-effect bugs.

### Mission 12: The Full API Contract
**Tier:** Mid-Level
**Time Estimate:** 70 minutes
**Goal:** Map default collection REST endpoints to handlers.
**The Concept:** The API contract is the menu at the CMS service counter: each method/path pair promises a handler.
**Design Intent Before You Read the Code:** Default collection endpoints are declared centrally and wrapped as internal endpoints.
**Find It In The Code:** Open `packages/payload/src/collections/endpoints/index.ts` lines 1-93.

```ts
export const defaultCollectionEndpoints: Endpoint[] = [
  ...wrapInternalEndpoints([
    { handler: countHandler, method: 'get', path: '/count' },
    { handler: createHandler, method: 'post', path: '/' },
    { handler: findHandler, method: 'get', path: '/' },
    { handler: updateByIDHandler, method: 'patch', path: '/:id' },
  ]),
]
// The contract is declarative: method + path + handler.
```

Source: [packages/payload/src/collections/endpoints/index.ts:19-93].
**The Aha Moment:** You can learn the REST API by reading one endpoint map before opening handlers.
**Socratic Checkpoint:** 5 questions. Which path lists documents? Which path creates a document? Which path finds by ID? Which routes are version-related? Why wrap internal endpoints?

How to self-grade: Strong answers cite create/find/findByID/version/update routes [packages/payload/src/collections/endpoints/index.ts:26-90] and know that handlers delegate to operations [packages/payload/src/collections/endpoints/find.ts:16-30] [packages/payload/src/collections/endpoints/create.ts:18-29].
**Connects To:** Mission 13, because endpoint matching happens in middleware-like dispatcher code.

### Mission 13: The Middleware Chain
**Tier:** Mid-Level
**Time Estimate:** 75 minutes
**Goal:** Trace a REST request through normalization, request creation, route matching, and response wrapping.
**The Concept:** Middleware is the conveyor belt that turns a raw HTTP box into a Payload-ready work order.
**Design Intent Before You Read the Code:** Next REST handler formats the path; `handleEndpoints` creates request context, strips API base path, selects collection/global endpoint, and wraps the response.
**Find It In The Code:** Open `packages/next/src/routes/rest/index.ts` lines 8-48 and `packages/payload/src/utilities/handleEndpoints.ts` lines 134-273.

```ts
const response = await handleEndpoints({
  config,
  path: formatAdminURL({ apiRoute: awaitedConfig.routes.api, path: `/${awaitedParams.slug.map(encodeURIComponent).join('/')}` }),
  request,
})
// Next adapter converts catch-all slug params into the API path Payload expects.
```

Source: [packages/next/src/routes/rest/index.ts:34-45].

```ts
req = await createPayloadRequest({ canSetHeaders: true, config: incomingConfig, request })
const pathname = path ?? new URL(req.url!).pathname
let adjustedPathname = pathname.replace(baseAPIPath, '')
// Raw request becomes PayloadRequest, then API prefix is removed.

const endpoint = endpoints?.find((endpoint) => {
  if (endpoint.method !== req.method?.toLowerCase()) return false
  const matchResult = match(endpoint.path, { decode: decodeURIComponent })(adjustedPathname)
  if (!matchResult) return false
  req.routeParams = matchResult.params as Record<string, unknown>
  return true
})
```

Source: [packages/payload/src/utilities/handleEndpoints.ts:134-239].
**The Aha Moment:** The route handler is selected only after the request is enriched with Payload context.
**Socratic Checkpoint:** 5 questions. Where is the API path formatted? Where is `PayloadRequest` created? How does the code detect collection routes? How are dynamic route params captured? Where are CORS headers added?

How to self-grade: Strong answers cite Next path formatting [packages/next/src/routes/rest/index.ts:34-45], request creation [packages/payload/src/utilities/handleEndpoints.ts:134-140], collection/global detection [packages/payload/src/utilities/handleEndpoints.ts:158-193], route matching [packages/payload/src/utilities/handleEndpoints.ts:215-239], and response wrapping [packages/payload/src/utilities/handleEndpoints.ts:264-273].
**Connects To:** Mission 14, because full feature tracing uses this chain.

### Mission 14: End-to-End Feature Trace
**Tier:** Mid-Level
**Time Estimate:** 90 minutes
**Goal:** Trace the admin collection list from URL to UI.
**The Concept:** A full-stack trace is following one document shelf from navigation, to permission check, to database, to table display.
**Design Intent Before You Read the Code:** The list feature crosses generated page, `RootPage`, `initReq`, `renderListView`, Payload operations, and `DefaultListView`.
**Find It In The Code:** Open `app/(payload)/admin/[[...segments]]/page.tsx` lines 19-24, `packages/next/src/views/Root/index.tsx` lines 64-159, `packages/next/src/views/List/index.tsx` lines 126-153 and 328-344, `packages/payload/src/collections/operations/find.ts` lines 122-222, and `packages/ui/src/views/List/index.tsx` lines 182-352.

```tsx
RootPage({ config, importMap, params, searchParams }) // Generated page starts the trace.
```

Source: [app/(payload)/admin/[[...segments]]/page.tsx:22-24].

```ts
data = await req.payload.find({
  collection: collectionSlug,
  overrideAccess: false, // Security-critical: respect collection access.
  req,
  select,
  sort: query?.sort,
  user,
  where: whereWithMergedSearch,
})
```

Source: [packages/next/src/views/List/index.tsx:328-344].

```tsx
<SelectionProvider docs={docs} totalDocs={data?.totalDocs}>
  <CollectionListHeader ... />
  <ListControls ... />
  <RelationshipProvider>{Table}</RelationshipProvider>
  <PageControls collectionConfig={collectionConfig} />
</SelectionProvider>
```

Source: [packages/ui/src/views/List/index.tsx:182-352].
**The Aha Moment:** The table is the visible tip of a route, request, permission, query, DB, and provider chain.
**Socratic Checkpoint:** 5 questions. Which file starts the admin trace? Where are permissions checked? Where is the database read requested? Which operation enforces access? Which component renders the table?

How to self-grade: Strong answers cite generated page [app/(payload)/admin/[[...segments]]/page.tsx:19-24], admin redirect check [packages/next/src/views/Root/index.tsx:146-159], list read [packages/next/src/views/List/index.tsx:328-344], operation access [packages/payload/src/collections/operations/find.ts:122-142], and client rendering [packages/ui/src/views/List/index.tsx:182-352].
**Connects To:** Mission 18, because architecture decisions become visible through end-to-end traces.

### Mission 15: Read the Diff Like an Engineer
**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** Practice reviewing a realistic list-view change.
**The Concept:** A diff is a proposed story about the system. Your job is to ask whether the story respects existing contracts.
**Design Intent Before You Read the Code:** List view changes must preserve preferences, forced select fields, access-aware reads, and client provider assumptions.
**Find It In The Code:** Open `packages/next/src/views/List/index.tsx` lines 136-153, 257-280, 328-344, and `packages/ui/src/views/List/index.tsx` lines 182-352.

```ts
const columns = getColumns(...)
const select = transformColumnsToSelect(columns)
appendUploadSelectFields({ collectionConfig, select })
appendDateTimezoneSelectFields({ fields: collectionConfig.flattenedFields, select })
if (collectionConfig.orderable === true) select._order = true
if (collectionConfig.versions?.drafts) select._status = true
// Review question: did the diff keep every display-required field selected?
```

Source: [packages/next/src/views/List/index.tsx:248-280].
**The Aha Moment:** Good review follows contracts, not personal preference.
**Socratic Checkpoint:** 5 questions. What is the riskiest part of adding a column? What access flag must remain false? Which client providers assume `docs` exists? How could preferences be unintentionally changed? What test would catch a missing `_status`?

How to self-grade: Strong answers cite select construction [packages/next/src/views/List/index.tsx:248-280], safe read [packages/next/src/views/List/index.tsx:328-344], preference upsert [packages/next/src/views/List/index.tsx:143-153], and provider nesting [packages/ui/src/views/List/index.tsx:184-352].
**Connects To:** Mission 19, because bug prediction is advanced diff reading.

### Mission 16: Composition Over Inheritance
**Tier:** Mid-Level
**Time Estimate:** 55 minutes
**Goal:** See how the admin UI composes behavior with providers and slots.
**The Concept:** The list page is built like a CMS dashboard assembled from panels, not a subclass hierarchy.
**Design Intent Before You Read the Code:** `DefaultListView` composes providers, header, controls, optional hierarchy table, regular table, empty state, page controls, and after/before slots.
**Find It In The Code:** Open `packages/ui/src/views/List/index.tsx` lines 182-352.

```tsx
<TableColumnsProvider collectionSlug={collectionSlug} columnState={columnState}>
  <SelectionProvider docs={docs} totalDocs={data?.totalDocs}>
    {BeforeList}
    <CollectionListHeader ... />
    <ListControls ... />
    {hierarchyData ? <HierarchyTable ... /> : <RelationshipProvider>{Table}</RelationshipProvider>}
    <PageControls collectionConfig={collectionConfig} />
    {AfterList}
  </SelectionProvider>
</TableColumnsProvider>
```

Source: [packages/ui/src/views/List/index.tsx:182-352].
**The Aha Moment:** Composition lets the same list shell support normal, hierarchy, selection, upload, and custom slot behavior.
**Socratic Checkpoint:** 5 questions. Which providers wrap the list? What slot props are rendered? How does hierarchy mode alter rendering? Where does pagination appear? Why is this more flexible than inheritance?

How to self-grade: Strong answers cite provider nesting [packages/ui/src/views/List/index.tsx:182-186], slots [packages/ui/src/views/List/index.tsx:187-238] [packages/ui/src/views/List/index.tsx:312-343], hierarchy branch [packages/ui/src/views/List/index.tsx:239-270], and pagination [packages/ui/src/views/List/index.tsx:313-350].
**Connects To:** Mission 18, because composition is an architecture decision.

### Mission 17: TypeScript's Hidden Work
**Tier:** Mid-Level
**Time Estimate:** 65 minutes
**Goal:** Identify where TypeScript is carrying complexity for you.
**The Concept:** TypeScript is the invisible index in the CMS: it helps you find legal paths through config and data.
**Design Intent Before You Read the Code:** Operation generics, form action unions, and path aliases prevent many categories of mistakes, while `any` marks areas where discipline is weaker.
**Find It In The Code:** Open `packages/payload/src/collections/operations/find.ts` lines 38-65, `packages/ui/src/forms/Form/types.ts` lines 155-225 and 263-330, and `packages/ui/src/hooks/usePayloadAPI.ts` lines 11-27.

```ts
export type UPDATE = {
  path: string
  type: 'UPDATE'
} & Partial<FormField>
// Reducers can switch on type and know which fields exist.

export type FormFieldsContext = [FormState, Dispatch<FieldAction>]
// Context exposes both state and a typed dispatcher.
```

Source: [packages/ui/src/forms/Form/types.ts:178-181] [packages/ui/src/forms/Form/types.ts:260-263].

```ts
type Result = [{ data: any; isError: boolean; isLoading: boolean }, { setParams: React.Dispatch<unknown> }]
// Useful but weak: callers do not get a typed data shape from usePayloadAPI.
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:11-27].
**The Aha Moment:** Strong types reveal design intent; weak types reveal places to review carefully.
**Socratic Checkpoint:** 5 questions. What does `TSlug` preserve? How do action unions help reducers? Which hook returns `any` data? What risk does `unknown` params create? Where do path aliases point UI imports?

How to self-grade: Strong answers cite operation generics [packages/payload/src/collections/operations/find.ts:60-65], action unions [packages/ui/src/forms/Form/types.ts:155-225], context contract [packages/ui/src/forms/Form/types.ts:263-330], weak hook result [packages/ui/src/hooks/usePayloadAPI.ts:11-27], and tsconfig aliases [tsconfig.base.json:33-45].
**Connects To:** Mission 23, because missing tests often compensate for weak types.
