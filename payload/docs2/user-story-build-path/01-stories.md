# User Stories

## Story 1: Clarify Empty Collection List Text
**Difficulty:** Easy
**Estimated Time:** 1 hour
**Skills You'll Practice:** reading JSX, i18n call tracing, small UI edits
**The Story:** As a CMS editor, I want the empty collection list state to explain that filters may be hiding documents so that I know what to try next.
**Acceptance Criteria:**
- [ ] Empty non-trash list views still show the existing no-results title.
- [ ] Empty list description mentions that filters or search can hide results.
- [ ] Trash empty state still uses the trash-specific message.
**Files You'll Likely Touch:** `packages/ui/src/views/List/index.tsx` because it renders `NoListResults` for empty collection lists [packages/ui/src/views/List/index.tsx:276-310].
**High-Level Implementation Plan:**
1. In `packages/ui/src/views/List/index.tsx`, find the `NoListResults` description branch.
2. Preserve the `viewType === 'trash'` behavior.
3. Adjust only the non-trash description expression.
4. Verify the component still passes `title`, `description`, and `Actions` correctly.
**Tips:**
- The empty state is inside `DefaultListView`, not the server list renderer [packages/ui/src/views/List/index.tsx:40-122].
- Trash has its own translation path [packages/ui/src/views/List/index.tsx:302-309].
- Avoid changing `NoListResults` globally unless the story asks for all empty states.
**What Could Go Wrong:**
- You accidentally change the trash empty state.
- You put text in a branch that never renders because `docs?.length === 0` controls the component.
**Stretch Goal:** Add a different message when `isGroupingBy` is true.
**Connects To:** Story 2 prepares you to change another small list header behavior.

## Story 2: Show Collection Slug In The List Header On Small Screens
**Difficulty:** Easy
**Estimated Time:** 1.5 hours
**Skills You'll Practice:** prop tracing, responsive condition reading, component boundaries
**The Story:** As a developer using the admin, I want to see the collection slug near the list heading on small screens so that I can distinguish similar labels.
**Acceptance Criteria:**
- [ ] The slug appears only when `smallBreak` is true.
- [ ] The slug appears in the list header area, not inside the table.
- [ ] Existing create/upload/trash controls still render.
**Files You'll Likely Touch:** `packages/ui/src/views/List/index.tsx` because it passes `smallBreak` and collection data to `CollectionListHeader` [packages/ui/src/views/List/index.tsx:189-218]. `packages/ui/src/views/List/ListHeader/index.tsx` because the header consumes list header props [packages/ui/src/views/List/ListHeader/index.tsx:72-75].
**High-Level Implementation Plan:**
1. Inspect `CollectionListHeader` props and render structure.
2. Add a small slug display controlled by `smallBreak`.
3. Pass any missing value from `DefaultListView` to `CollectionListHeader`.
4. Keep styling local to the header if a stylesheet exists.
**Tips:**
- `DefaultListView` already computes `smallBreak` from `useWindowInfo()` [packages/ui/src/views/List/index.tsx:105-109].
- `collectionSlug` is already available in `DefaultListView` props [packages/ui/src/views/List/index.tsx:40-66].
- Keep the slug display secondary; the collection label remains primary [packages/ui/src/views/List/index.tsx:101-103].
**What Could Go Wrong:**
- You add the slug in `DefaultListView` and duplicate header layout.
- You show slug on desktop because the condition is in the wrong component.
**Stretch Goal:** Add a tooltip explaining that the slug is the API identifier.
**Connects To:** Story 3 builds confidence with small state/display condition changes.

## Story 3: Add Loading Copy To Payload API Hook Consumers
**Difficulty:** Easy
**Estimated Time:** 2 hours
**Skills You'll Practice:** hook reading, loading state, safe UI fallback
**The Story:** As an admin user, I want API-powered panels to show a consistent loading message so that slow requests feel intentional.
**Acceptance Criteria:**
- [ ] At least one existing `usePayloadAPI` consumer shows a loading message when `isLoading` is true.
- [ ] Error behavior remains unchanged.
- [ ] No new request is triggered only because the loading message renders.
**Files You'll Likely Touch:** `packages/ui/src/hooks/usePayloadAPI.ts` to understand the hook contract [packages/ui/src/hooks/usePayloadAPI.ts:29-110]. One UI consumer found by searching `usePayloadAPI`.
**High-Level Implementation Plan:**
1. Search for `usePayloadAPI` consumers.
2. Pick the smallest consumer.
3. Add a loading branch that reads `isLoading`.
4. Do not change hook internals unless the consumer cannot express the state.
**Tips:**
- `usePayloadAPI` returns `[{ data, isError, isLoading }, { setParams }]` [packages/ui/src/hooks/usePayloadAPI.ts:11-27].
- The hook already avoids fetches when `url` is empty [packages/ui/src/hooks/usePayloadAPI.ts:87-92].
- Keep params stable if you introduce new params objects.
**What Could Go Wrong:**
- You change `usePayloadAPI` and affect all consumers.
- You create an inline params object that causes repeated effect work.
**Stretch Goal:** Add a typed wrapper for the chosen consumer's data shape.
**Connects To:** Story 4 uses existing data in a richer UI.

## Story 4: Add A "Showing X Of Y" Summary To Collection Lists
**Difficulty:** Medium
**Estimated Time:** 3 hours
**Skills You'll Practice:** list data reading, provider state, UI placement
**The Story:** As a CMS editor, I want a summary of how many documents are shown out of the total so that pagination feels clearer.
**Acceptance Criteria:**
- [ ] Summary renders when list data exists.
- [ ] Summary uses `docs.length` and `data.totalDocs`.
- [ ] Summary does not render on empty lists.
- [ ] Summary works for upload and non-upload collections.
**Files You'll Likely Touch:** `packages/ui/src/views/List/index.tsx` because it computes `docs` and reads `data` from `useListQuery` [packages/ui/src/views/List/index.tsx:86-122]. `packages/ui/src/views/List/ListSelection/index.tsx` may be useful because it already reads selection counts [packages/ui/src/views/List/ListSelection/index.tsx:40-43].
**High-Level Implementation Plan:**
1. In `DefaultListView`, identify where list controls and table render.
2. Add a summary near `ListControls` or above the table.
3. Use `docs?.length` and `data?.totalDocs`.
4. Guard against `docs` being undefined.
**Tips:**
- Upload collections remap `docs`, but `data.totalDocs` remains in `useListQuery` data [packages/ui/src/views/List/index.tsx:111-122].
- Empty state renders separately when `docs?.length === 0` [packages/ui/src/views/List/index.tsx:276-310].
- Avoid putting summary inside `SelectionProvider` state unless it needs selection.
**What Could Go Wrong:**
- You count `data.docs.length` and miss upload formatting logic.
- Summary appears in hierarchy mode with confusing counts.
**Stretch Goal:** Hide the summary when grouped results are active.
**Connects To:** Story 5 prepares you to add UI based on existing query data.

## Story 5: Add A Query Modified Indicator
**Difficulty:** Medium
**Estimated Time:** 3.5 hours
**Skills You'll Practice:** context reading, query state, conditional UI
**The Story:** As an editor, I want to know when the current list query has been changed from the default so that I can reset filters confidently.
**Acceptance Criteria:**
- [ ] Indicator appears when `ListQueryProvider` marks the query modified.
- [ ] Indicator disappears when the provider state is not modified.
- [ ] Indicator does not alter query behavior.
**Files You'll Likely Touch:** `packages/ui/src/providers/ListQuery/index.tsx` because it owns `modified` [packages/ui/src/providers/ListQuery/index.tsx:35-43] and exposes contexts [packages/ui/src/providers/ListQuery/index.tsx:165-186]. `packages/ui/src/views/List/index.tsx` because it renders list controls [packages/ui/src/views/List/index.tsx:219-237].
**High-Level Implementation Plan:**
1. Inspect `ListQuery` context exports and find how to read modified state.
2. Add a small indicator near `ListControls`.
3. Use the existing provider state rather than duplicating query comparison.
4. Verify search/page/sort changes still go through `refineListData`.
**Tips:**
- `setModified` is called inside `refineListData` [packages/ui/src/providers/ListQuery/index.tsx:61-64].
- `ListQueryModifiedContext` wraps children [packages/ui/src/providers/ListQuery/index.tsx:183-185].
- The provider already exposes `setModified` in its value [packages/ui/src/providers/ListQuery/index.tsx:165-186].
**What Could Go Wrong:**
- You create new modified state in the list component and it drifts from provider state.
- Indicator appears in drawers where query changes are intentionally local.
**Stretch Goal:** Add a reset action that calls `refineListData` with default query values.
**Connects To:** Story 6 adds a new state behavior with more moving pieces.

## Story 6: Add A Client-Side "Refresh List" Action
**Difficulty:** Medium
**Estimated Time:** 4 hours
**Skills You'll Practice:** router refresh, list actions, state refresh boundaries
**The Story:** As a CMS editor, I want a refresh action on collection lists so that I can reload documents after background changes.
**Acceptance Criteria:**
- [ ] Refresh action appears near existing list controls or header actions.
- [ ] Clicking it calls `router.refresh()`.
- [ ] It does not clear current search/filter/page query.
- [ ] It works in regular list mode.
**Files You'll Likely Touch:** `packages/ui/src/views/List/index.tsx` because it already uses `useRouter` and passes header/list controls props [packages/ui/src/views/List/index.tsx:6-8] [packages/ui/src/views/List/index.tsx:84-89] [packages/ui/src/views/List/index.tsx:189-237]. `packages/ui/src/views/List/ListHeader/index.tsx` if the action belongs in the header.
**High-Level Implementation Plan:**
1. Decide whether the action belongs in `CollectionListHeader` or `ListControls`.
2. Use the existing `router` from `DefaultListView`.
3. Add a callback that calls `router.refresh()`.
4. Pass the callback to the chosen child component.
5. Keep URL search params untouched.
**Tips:**
- Bulk upload uses `setOnSuccess(() => router.refresh())`, which is the local pattern for refreshing list data [packages/ui/src/views/List/index.tsx:124-128].
- Do not call `refineListData` for a pure refresh.
- Keep the action disabled only if the list is already in a loading state you can prove exists.
**What Could Go Wrong:**
- You use `router.replace` and accidentally change query state.
- You add the button inside a branch that only renders for uploads or hierarchy.
**Stretch Goal:** Show a short "Refreshed" status after completion.
**Connects To:** Story 7 because it introduces an endpoint-level change.

## Story 7: Add A Lightweight Collection Health Endpoint
**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** endpoint maps, handlers, response contracts, tests
**The Story:** As a developer, I want a simple endpoint that reports whether a collection slug resolves so that tooling can verify configuration.
**Acceptance Criteria:**
- [ ] New endpoint returns success for an existing collection.
- [ ] New endpoint returns not found or error for a missing collection.
- [ ] Response includes the collection slug and whether it is visible to the current request.
- [ ] Endpoint uses existing request and CORS patterns.
**Files You'll Likely Touch:** `packages/payload/src/collections/endpoints/index.ts` because default endpoints are declared there [packages/payload/src/collections/endpoints/index.ts:19-93]. A new handler file under `packages/payload/src/collections/endpoints/`. `packages/payload/src/utilities/handleEndpoints.ts` to understand route params and response wrapping [packages/payload/src/utilities/handleEndpoints.ts:215-273].
**High-Level Implementation Plan:**
1. Add a new handler file under collection endpoints.
2. Use `getRequestCollection(req)` to resolve the collection.
3. Return JSON using `headersWithCors`.
4. Add the endpoint to `defaultCollectionEndpoints`.
5. Add a unit or integration test depending on how much request context you need.
**Tips:**
- Follow `findHandler` shape for thin handlers and CORS headers [packages/payload/src/collections/endpoints/find.ts:10-38].
- Endpoint paths are matched after collection slug stripping [packages/payload/src/utilities/handleEndpoints.ts:185-193].
- Keep business logic small; this endpoint is diagnostic.
**What Could Go Wrong:**
- You add a root config endpoint instead of a collection endpoint.
- You forget that `handleEndpoints` injects `routeParams.collection`.
**Stretch Goal:** Include whether the collection has uploads, drafts, or trash enabled.
**Connects To:** Story 8 because full-stack features need endpoint and UI integration.

## Story 8: Add A List View "Locked Documents" Filter
**Difficulty:** Hard
**Estimated Time:** 8 hours
**Skills You'll Practice:** list query, operation metadata, UI controls, server filtering
**The Story:** As an editor, I want to filter a collection list to documents currently locked by another user so that I can avoid editing conflicts.
**Acceptance Criteria:**
- [ ] Filter appears only when lock metadata is available.
- [ ] Filter updates list query state.
- [ ] Server data includes lock status.
- [ ] Filtered results show only locked documents.
- [ ] Existing pagination and search continue to work.
**Files You'll Likely Touch:** `packages/next/src/views/List/index.tsx` because it requests `includeLockStatus` and reads list data [packages/next/src/views/List/index.tsx:328-344]. `packages/payload/src/collections/operations/find.ts` because it enriches docs with `_isLocked` [packages/payload/src/collections/operations/find.ts:233-284]. `packages/ui/src/providers/ListQuery/index.tsx` because filters update query state [packages/ui/src/providers/ListQuery/index.tsx:61-133]. `packages/ui/src/views/List/index.tsx` because list controls render in the client [packages/ui/src/views/List/index.tsx:219-237].
**High-Level Implementation Plan:**
1. Confirm `_isLocked` is selected/enriched for list reads.
2. Decide whether locked filtering is server-side where condition or post-read filtering.
3. Add query state for locked-only filter.
4. Add UI control near list filters.
5. Ensure pagination reflects filtered results.
6. Add tests around locked and unlocked docs.
**Tips:**
- Lock data is added after the main DB read, so server-side filtering may need design beyond a simple `where` [packages/payload/src/collections/operations/find.ts:233-284].
- `ListQueryProvider` already handles `where` changes [packages/ui/src/providers/ListQuery/index.tsx:128-133].
- Think carefully about pagination if filtering happens after DB results.
**What Could Go Wrong:**
- Filtering after pagination produces pages with too few docs.
- Filtering ignores stale locks because valid locks are time-based [packages/payload/src/collections/operations/find.ts:237-278].
**Stretch Goal:** Add "locked by me" versus "locked by others."
**Connects To:** Story 9 because complex list behavior often requires persistence or new domain state.

## Story 9: Add Saved Personal List Page Size
**Difficulty:** Hard
**Estimated Time:** 8 hours
**Skills You'll Practice:** preferences, server rendering, client controls, persistence
**The Story:** As an editor, I want my preferred page size saved per collection so that list views open the way I like.
**Acceptance Criteria:**
- [ ] Changing per-page updates the current list.
- [ ] Preference persists per collection.
- [ ] Reloading the list uses the saved limit.
- [ ] Query preset behavior still takes priority where already designed.
**Files You'll Likely Touch:** `packages/next/src/views/List/index.tsx` because it upserts collection preferences and computes query limit [packages/next/src/views/List/index.tsx:143-153] [packages/next/src/views/List/index.tsx:194-200]. `packages/ui/src/providers/ListQuery/index.tsx` because `handlePerPageChange` updates limit and page [packages/ui/src/providers/ListQuery/index.tsx:106-111]. `packages/ui/src/views/List/index.tsx` because `PageControls` renders pagination controls [packages/ui/src/views/List/index.tsx:313-350].
**High-Level Implementation Plan:**
1. Trace current limit calculation in `renderListView`.
2. Trace per-page updates in `ListQueryProvider`.
3. Confirm preferences already store limit.
4. Adjust priority order only if acceptance criteria require it.
5. Add an integration or component test around changing limit and reloading.
**Tips:**
- `upsertPreferences` already stores `limit` when it is numeric [packages/next/src/views/List/index.tsx:143-153].
- `query.limit` is later set from collection preferences or default limit [packages/next/src/views/List/index.tsx:194-196].
- Be careful with query presets, which can also affect list state [packages/next/src/views/List/index.tsx:155-187].
**What Could Go Wrong:**
- Saved limit overrides a query preset unexpectedly.
- Limit changes reset filters because the wrong query object is merged.
**Stretch Goal:** Add a reset-to-default page size action.
**Connects To:** Story 10 because persistence and performance concerns converge in architecture work.

## Story 10: Design A Safer, Faster List Data Cache
**Difficulty:** Expert
**Estimated Time:** 16 hours
**Skills You'll Practice:** architecture design, caching, invalidation, access control, performance testing
**The Story:** As a high-volume admin user, I want collection list pages to load faster without leaking data so that large CMS projects remain responsive.
**Acceptance Criteria:**
- [ ] Design document explains cache key inputs: collection, user/access context, locale, query, select, sort, trash, and page.
- [ ] Cache does not bypass `overrideAccess: false` behavior.
- [ ] Cache invalidates or avoids stale data after create/update/delete operations.
- [ ] Implementation includes tests proving restricted users do not see another user's cached result.
- [ ] Performance measurement demonstrates fewer repeated expensive reads for identical safe requests.
**Files You'll Likely Touch:** `packages/next/src/views/List/index.tsx` because it constructs list read inputs [packages/next/src/views/List/index.tsx:328-344]. `packages/payload/src/collections/operations/find.ts` because it enforces access and performs reads [packages/payload/src/collections/operations/find.ts:122-222]. `packages/payload/src/collections/operations/create.ts` because writes affect invalidation [packages/payload/src/collections/operations/create.ts:274-346]. `packages/payload/src/database/createDatabaseAdapter.ts` if cache sits near adapter defaults [packages/payload/src/database/createDatabaseAdapter.ts:24-62]. Tests under `test/` or `packages/**/*.spec.ts` depending on design [vitest.config.ts:40-105].
**High-Level Implementation Plan:**
1. Write a short design note before coding.
2. Identify safe cache boundary: before DB read, after access constraints are combined, or outside Payload operations.
3. Define cache key and invalidation rules.
4. Implement the smallest cache for list reads only.
5. Add security tests for user-specific access.
6. Add performance measurement or test instrumentation.
7. Document risks and rollback plan.
**Tips:**
- `findOperation` combines `where` with `accessResult`, so caching before that can leak data [packages/payload/src/collections/operations/find.ts:122-155].
- List view passes `select`, `sort`, `trash`, `locale`, `page`, and `limit`; all matter for cache correctness [packages/next/src/views/List/index.tsx:328-344].
- Writes such as `createOperation` can save versions and run hooks, so invalidation must account for more than raw DB writes [packages/payload/src/collections/operations/create.ts:330-430].
- Start with opt-in cache instrumentation before default behavior.
**What Could Go Wrong:**
- Cache key omits user/access context and leaks documents.
- Cache invalidates too broadly and gives no performance benefit.
- Cache bypasses hooks or lock metadata expectations.
**Stretch Goal:** Add a debug header or log entry for cache hit/miss during development.
**Connects To:** This is the capstone story because it requires routing, state, operations, access, persistence, and performance judgment.
