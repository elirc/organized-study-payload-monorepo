# Senior Engineer Guide

## Architectural Critique

Scores use 1 as weak and 5 as strong.

- Scalability: 4. The monorepo isolates core, UI, Next integration, adapters, plugins, and tests into packages [CLAUDE.md:5-31], and Turbo caches build outputs [turbo.json:8-24]. Risk: cross-package path aliases can hide runtime boundary mistakes [tsconfig.base.json:33-91].
- TypeScript discipline: 4. Strict compiler settings are strong [tsconfig.base.json:2-24], but central adapter code still contains `@ts-expect-error` comments labeled as strictness vestiges [packages/payload/src/database/createDatabaseAdapter.ts:18-24] [packages/payload/src/database/createDatabaseAdapter.ts:40-62].
- Separation of concerns: 4. Generated routes delegate, Next integration routes/views coordinate, Payload operations enforce domain rules, and UI components render [app/(payload)/api/[...slug]/route.ts:3-10] [packages/next/src/routes/rest/index.ts:34-45] [packages/payload/src/collections/operations/find.ts:122-222] [packages/ui/src/views/List/index.tsx:182-352].
- Testability: 4. Vitest has unit, integration, and eval projects [vitest.config.ts:31-105], and scripts expose integration/e2e/type tests [package.json:145-159]. Risk: list view integration crosses many layers and likely needs targeted tests when behavior changes.
- Maintainability: 4. Operation functions are long but staged with clear phases such as access, find, hooks, and after-read [packages/payload/src/collections/operations/find.ts:68-174] [packages/payload/src/collections/operations/find.ts:293-343]. Risk: high phase count makes regression review demanding.
- Security posture: 4. Admin access redirects happen in `RootPage` [packages/next/src/views/Root/index.tsx:146-159], auth strategies run centrally [packages/payload/src/auth/executeAuthStrategies.ts:5-38], access runs in operations [packages/payload/src/auth/executeAccess.ts:13-42], and list reads use `overrideAccess: false` [packages/next/src/views/List/index.tsx:328-344]. Risk: local API callers can still bypass access if they choose the wrong options.
- Performance: 3. List rendering forces select only for needed columns and metadata [packages/next/src/views/List/index.tsx:248-280], but lock status may trigger additional reads per list request [packages/payload/src/collections/operations/find.ts:233-270].

## Performance Audit

Finding 1: `usePayloadAPI` rebuilds `search` during render and depends on it in `useEffect` [packages/ui/src/hooks/usePayloadAPI.ts:40-48] [packages/ui/src/hooks/usePayloadAPI.ts:50-101]. If a caller passes a newly allocated params object every render, the string can still stabilize, but expensive stringify work repeats.

Corrected pattern:

```tsx
const search = useMemo(() => qs.stringify({ locale, ...(typeof params === 'object' ? params : {}) }, { addQueryPrefix: true }), [locale, params])
// Memoize search construction when params are stable. Callers should also memoize params objects.
```

Finding 2: Lock metadata in `findOperation` performs a secondary `payload.find` and then scans `validLockedDocs` for each doc [packages/payload/src/collections/operations/find.ts:233-284]. For large page sizes, a map by document ID avoids repeated `find`.

Corrected pattern:

```ts
const locksByDocumentID = new Map(validLockedDocs.map((lock) => [lock?.document?.value, lock]))
// Build once, then do O(1) lookup per doc.
for (const doc of result.docs) {
  const lockedDoc = locksByDocumentID.get(doc.id)
  doc._isLocked = Boolean(lockedDoc)
  doc._userEditing = lockedDoc ? lockedDoc?.user?.value : null
}
```

Finding 3: List rendering intentionally selects active columns, upload fields, timezone siblings, order metadata, and draft status [packages/next/src/views/List/index.tsx:257-280]. A performance regression would happen if a change selected full documents for every list page.

Corrected pattern:

```ts
const select = transformColumnsToSelect(columns) // Start narrow.
appendUploadSelectFields({ collectionConfig, select }) // Add only display-required upload fields.
appendDateTimezoneSelectFields({ fields: collectionConfig.flattenedFields, select }) // Add required timezone siblings.
```

Source: [packages/next/src/views/List/index.tsx:257-270].

## Security Audit

Finding 1: Local API calls must preserve access. The list view uses `overrideAccess: false`, `req`, and `user` when reading docs [packages/next/src/views/List/index.tsx:328-344]. That is the pattern to copy.

Corrected pattern:

```ts
await req.payload.find({
  collection: collectionSlug,
  overrideAccess: false, // Do not bypass collection access.
  req,                   // Preserve locale, i18n, route context, and auth context.
  user,                  // Keep current user explicit for local API behavior.
  where,
})
```

Finding 2: Endpoint handlers should return through the central dispatcher so CORS and response headers are merged. `handleEndpoints` wraps handler responses with `headersWithCors` and `mergeHeaders` [packages/payload/src/utilities/handleEndpoints.ts:264-273].

Corrected pattern:

```ts
const response = await handler(req)
return new Response(response.body, {
  headers: headersWithCors({ headers: mergeHeaders(req.responseHeaders ?? new Headers(), response.headers), req }),
  status: response.status,
})
```

Finding 3: Admin route access is centralized. A new admin view should respect `RootPage`'s permission redirect rather than implementing its own partial auth gate [packages/next/src/views/Root/index.tsx:146-159].

## TypeScript Discipline Review

Strong:

- `strict`, `noUncheckedIndexedAccess`, and `noImplicitOverride` are enabled [tsconfig.base.json:2-7].
- Public operations carry collection slug generics through return types [packages/payload/src/collections/operations/find.ts:60-65].
- Form reducer actions use discriminated unions [packages/ui/src/forms/Form/types.ts:155-225].

Weak spots:

- `createDatabaseAdapter` has `@ts-expect-error` comments on default transaction functions [packages/payload/src/database/createDatabaseAdapter.ts:18-24] [packages/payload/src/database/createDatabaseAdapter.ts:40-62].
- `usePayloadAPI` returns `any` data and accepts `unknown` params, which is flexible but weak for callers [packages/ui/src/hooks/usePayloadAPI.ts:11-27].

## Custom Abstractions Inventory

- `RootPage`: admin route resolver, auth redirector, view renderer, and template wrapper [packages/next/src/views/Root/index.tsx:39-359].
- `handleEndpoints`: framework-agnostic REST dispatcher for Fetch Request/Response frameworks [packages/payload/src/utilities/handleEndpoints.ts:31-76].
- `createPayloadRequest`: converts Fetch Request into PayloadRequest [packages/payload/src/utilities/createPayloadRequest.ts:26-137].
- `ListQueryProvider`: URL/drawer query state manager for list pages [packages/ui/src/providers/ListQuery/index.tsx:20-186].
- `Form`: reducer-backed admin form engine [packages/ui/src/forms/Form/index.tsx:60-177] [packages/ui/src/forms/Form/index.tsx:248-470].
- `useField`: field-level state and validation hook [packages/ui/src/forms/useField/index.tsx:27-180].
- `createDatabaseAdapter`: shared adapter factory with migration and transaction defaults [packages/payload/src/database/createDatabaseAdapter.ts:24-62].

## Testing Assessment And Runnable Test

The repo has unit tests for `packages/**/*.spec.ts`, integration tests for `test/**/*int.spec.ts`, and eval tests under `test/evals/**/*.spec.ts` [vitest.config.ts:40-105]. Existing scripts expose `test:int`, database-specific integration variants, unit tests, and type tests [package.json:145-159].

Risky behavior to test: JSON method override for POST-as-GET in `handleEndpoints` appends `fallbackLocale=${data.depth}` instead of `data.fallbackLocale` [packages/payload/src/utilities/handleEndpoints.ts:96-107].

Proposed runnable unit test:

```ts
import { describe, expect, it, vi } from 'vitest'

import { handleEndpoints } from './handleEndpoints.js'

vi.mock('./createPayloadRequest.js', () => ({
  createPayloadRequest: vi.fn(async ({ request }) => {
    throw new Error(new URL(request.url).search)
  }),
}))

describe('handleEndpoints method override', () => {
  it('should preserve fallbackLocale from JSON override body', async () => {
    const request = new Request('http://localhost/api/posts', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-Payload-HTTP-Method-Override': 'GET',
      },
      body: JSON.stringify({ locale: 'en', fallbackLocale: 'de' }),
    })

    await expect(
      handleEndpoints({
        config: {} as any,
        request,
      }),
    ).rejects.toThrow('locale=en&fallbackLocale=de')
  })
})
```

Place next to `packages/payload/src/utilities/handleEndpoints.ts` as `handleEndpoints.spec.ts`. The test intentionally mocks `createPayloadRequest` because the bug happens before endpoint matching [packages/payload/src/utilities/handleEndpoints.ts:85-132].

## Bug Injection Exercise

Do not modify production code. Reproduce or test these by changing tests or using local branches.

1. Symptom: relationship field searches return the wrong fallback locale. Test scenario: POST to a GET override endpoint with JSON `{ locale: 'en', fallbackLocale: 'de' }` and assert the request query contains `fallbackLocale=de`; inspect override logic [packages/payload/src/utilities/handleEndpoints.ts:96-107].
2. Symptom: list pages show documents the user should not read. Test scenario: remove `overrideAccess: false` from a local API read in a branch and assert a restricted collection leaks into list data; compare the safe call [packages/next/src/views/List/index.tsx:328-344].
3. Symptom: changing list search does not update the URL in the normal admin page. Test scenario: call `handleSearchChange` in a component test and assert `router.replace` receives a query string; inspect `refineListData` [packages/ui/src/providers/ListQuery/index.tsx:61-97].
4. Symptom: upload collection list loses human-readable file sizes. Test scenario: render `DefaultListView` with upload data and assert `filesize` is formatted; inspect memoized docs mapping [packages/ui/src/views/List/index.tsx:111-122].
5. Symptom: form stays disabled after invalid server validation. Test scenario: make `beforeSubmit` return invalid field state and assert processing false, submitted true, disabled false, and state replaced [packages/ui/src/forms/Form/index.tsx:321-346].

## Git History Learning Exercise

Use these realistic commit messages as reading prompts:

1. `fix(next): preserve fallback locale during REST method override`  
   Implies a bug in framework request normalization; inspect `handleEndpoints` before touching operations [packages/payload/src/utilities/handleEndpoints.ts:85-132].

2. `perf(ui): avoid repeated lock lookup in collection list reads`  
   Implies list reads do extra lock processing after DB results; inspect `findOperation` lock block [packages/payload/src/collections/operations/find.ts:233-284].

3. `feat(ui): add query preset support to list view`  
   Implies server-side preferences and query merging changed; inspect list preference and preset logic [packages/next/src/views/List/index.tsx:143-187].

4. `refactor(payload): tighten database adapter transaction types`  
   Implies central TypeScript debt removal; inspect default transaction functions [packages/payload/src/database/createDatabaseAdapter.ts:18-24] [packages/payload/src/database/createDatabaseAdapter.ts:40-62].

5. `fix(admin): prevent unauthorized custom admin route access`  
   Implies route-level auth edge case; inspect `RootPage` public/custom route checks [packages/next/src/views/Root/index.tsx:146-159].

## If I Owned This Codebase: Refactor Plan

- Fix `fallbackLocale=${data.depth}` in `handleEndpoints`. Effort: XS. Impact: Medium. Evidence: typo appears in method override branch [packages/payload/src/utilities/handleEndpoints.ts:96-107].
- Add a unit test for method override query construction. Effort: S. Impact: Medium. Evidence: method override recurses before request creation [packages/payload/src/utilities/handleEndpoints.ts:85-132].
- Replace repeated lock lookup with a map. Effort: S. Impact: Medium for large lists. Evidence: `validLockedDocs.find` runs inside the docs loop [packages/payload/src/collections/operations/find.ts:280-284].
- Type `usePayloadAPI` generically. Effort: M. Impact: Medium. Evidence: current return `data` is `any` and options use `any`/`unknown` [packages/ui/src/hooks/usePayloadAPI.ts:11-27].
- Remove adapter factory `@ts-expect-error` debt. Effort: M. Impact: Medium. Evidence: comments identify strictness vestiges in central DB factory [packages/payload/src/database/createDatabaseAdapter.ts:18-24].
- Add a focused list-view integration test around `overrideAccess: false`, forced select fields, and query presets. Effort: L. Impact: High. Evidence: list rendering combines these concerns [packages/next/src/views/List/index.tsx:143-187] [packages/next/src/views/List/index.tsx:257-280] [packages/next/src/views/List/index.tsx:328-344].
