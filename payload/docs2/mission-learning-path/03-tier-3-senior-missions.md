# Tier 3 Senior Missions

### Mission 18: Reverse-Engineer the Architecture Decisions
**Tier:** Senior
**Time Estimate:** 80 minutes
**Goal:** Infer why this system separates generated routes, Next integration, UI, operations, and adapters.
**The Concept:** Architecture is a set of bets. Here, the bet is that generated app routes stay thin while packages own reusable platform behavior.
**Design Intent Before You Read the Code:** The architecture separates framework adapters from CMS operations so REST, admin, and local APIs can reuse the same business rules.
**Find It In The Code:** Open generated routes lines 1-10, Next REST lines 8-48, `handleEndpoints` lines 63-76 and 215-273, and `findOperation` lines 60-222.

```ts
export const GET = REST_GET(config) // Generated file depends on framework adapter.
```

Source: [app/(payload)/api/[...slug]/route.ts:6-6].

```ts
const response = await handleEndpoints({ config, path, request })
// Next integration does path adaptation, then delegates to Payload core.
```

Source: [packages/next/src/routes/rest/index.ts:34-45].

```ts
const result = await findOperation({ collection, req, where, select })
// Operation owns reusable CMS rules.
```

Source: [packages/payload/src/collections/endpoints/find.ts:16-30].
**The Aha Moment:** The main design choice is adapter thinness plus operation reuse.
**Socratic Checkpoint:** 5 questions. Why not put business logic in generated routes? Why keep handlers thin? What can reuse `findOperation`? What does `createPayloadRequest` centralize? What cost does this architecture create?

How to self-grade: Strong answers cite generated delegation [app/(payload)/api/[...slug]/route.ts:1-10], Next adapter [packages/next/src/routes/rest/index.ts:8-48], request creation [packages/payload/src/utilities/createPayloadRequest.ts:26-137], and operation phases [packages/payload/src/collections/operations/find.ts:68-222].
**Connects To:** Mission 21 and Mission 22, because architectural decisions create performance and security tradeoffs.

### Mission 19: Find the Bugs Before They Happen
**Tier:** Senior
**Time Estimate:** 75 minutes
**Goal:** Practice identifying likely regressions before running tests.
**The Concept:** Senior debugging starts before the bug report: you learn which joints are load-bearing.
**Design Intent Before You Read the Code:** Review request overrides, access flags, URL query sync, and form state cleanup because these are high-risk joints.
**Find It In The Code:** Open `handleEndpoints` lines 85-132, list read lines 328-344, `ListQueryProvider` lines 61-97, and `Form` lines 321-360.

```ts
if (data?.fallbackLocale) {
  url += `&fallbackLocale=${data.depth}` // Suspicious: fallbackLocale branch uses depth.
}
```

Source: [packages/payload/src/utilities/handleEndpoints.ts:96-107].

```ts
overrideAccess: false, // If changed, list reads may bypass collection access.
```

Source: [packages/next/src/views/List/index.tsx:328-344].
**The Aha Moment:** Bugs cluster where request shape, security context, and async state meet.
**Socratic Checkpoint:** 5 questions. What typo-like bug can you spot? What flag protects local API reads? Which function changes URL state? What happens when server validation fails? Which of these bugs would be invisible in TypeScript?

How to self-grade: Strong answers cite the fallback locale bug [packages/payload/src/utilities/handleEndpoints.ts:96-107], safe list read [packages/next/src/views/List/index.tsx:328-344], query URL mutation [packages/ui/src/providers/ListQuery/index.tsx:61-97], and invalid form handling [packages/ui/src/forms/Form/index.tsx:321-360].
**Connects To:** Mission 20, because bug injection turns prediction into tests.

### Mission 20: The Bug Injection Challenge
**Tier:** Senior
**Time Estimate:** 90 minutes
**Goal:** Design tests from user-visible symptoms without changing production code.
**The Concept:** A good bug exercise is a controlled fire drill for the CMS.
**Design Intent Before You Read the Code:** Each injected bug should map a symptom to a code path and a test scenario.
**Find It In The Code:** Open `handleEndpoints` lines 96-107, list read lines 328-344, upload docs mapping lines 111-122, and form invalid handling lines 321-360.

```tsx
if (isUploadCollection) {
  return data.docs.map((doc) => ({ ...doc, filesize: formatFilesize(doc.filesize) }))
  // If this breaks, upload lists show raw sizes or bad display values.
}
```

Source: [packages/ui/src/views/List/index.tsx:111-122].
**The Aha Moment:** User symptoms become useful when you can point to one code path and one proving test.
**Socratic Checkpoint:** 5 questions. Which bug would show as wrong locale? Which bug would show as unauthorized data? Which bug would show as ugly file sizes? Which bug would show as stuck submit state? Which test layer fits each?

How to self-grade: Strong answers cite each symptom's source path [packages/payload/src/utilities/handleEndpoints.ts:96-107] [packages/next/src/views/List/index.tsx:328-344] [packages/ui/src/views/List/index.tsx:111-122] [packages/ui/src/forms/Form/index.tsx:321-360] and choose unit, integration, or component tests based on the smallest proving layer [vitest.config.ts:40-105].
**Connects To:** Mission 23, because the next step is writing the missing test.

### Mission 21: Performance X-Ray
**Tier:** Senior
**Time Estimate:** 80 minutes
**Goal:** Identify performance-sensitive code in list rendering and operations.
**The Concept:** Performance X-ray means looking for repeated work per document, per render, or per request.
**Design Intent Before You Read the Code:** The list view narrows selected fields; `findOperation` enriches docs after DB reads; `usePayloadAPI` fetches on dependency changes.
**Find It In The Code:** Open list select lines 257-280, lock enrichment lines 233-284, and `usePayloadAPI` lines 40-101.

```ts
const select = transformColumnsToSelect(columns)
appendUploadSelectFields({ collectionConfig, select })
if (collectionConfig.versions?.drafts) select._status = true
// Good performance: read what the table needs, plus required metadata.
```

Source: [packages/next/src/views/List/index.tsx:257-280].

```ts
for (const doc of result.docs) {
  const lockedDoc = validLockedDocs.find((lock) => lock?.document?.value === doc.id)
  // Potential repeated scan: consider a Map if this becomes hot.
}
```

Source: [packages/payload/src/collections/operations/find.ts:280-284].
**The Aha Moment:** A list page is performance-sensitive because every request can touch many documents.
**Socratic Checkpoint:** 5 questions. What prevents full-document reads? Where is repeated per-doc work? What hook can refetch too often? What data structure could improve lock lookup? What metric would you capture?

How to self-grade: Strong answers cite select narrowing [packages/next/src/views/List/index.tsx:257-280], lock lookup [packages/payload/src/collections/operations/find.ts:233-284], fetch dependencies [packages/ui/src/hooks/usePayloadAPI.ts:40-101], and propose request count, DB time, render count, or flamegraph checks.
**Connects To:** Mission 23, because tests can protect performance-sensitive behavior.

### Mission 22: The Security Audit
**Tier:** Senior
**Time Estimate:** 80 minutes
**Goal:** Audit auth, access, and route safety.
**The Concept:** In a CMS, security is who may enter the admin, which shelves they may see, and which documents they may change.
**Design Intent Before You Read the Code:** Admin route access is checked in `RootPage`; identity is established by auth strategies; operation access is enforced by `executeAccess`; safe local reads preserve access.
**Find It In The Code:** Open `RootPage` lines 146-159, `executeAuthStrategies` lines 5-38, `executeAccess` lines 13-42, and list read lines 328-344.

```ts
if (!permissions.canAccessAdmin && !isPublicAdminRoute(...) && !isCustomAdminView(...)) {
  redirect(handleAuthRedirect({ config: payload.config, route: currentRoute, searchParams, user: req.user }))
}
// Route-level admin gate.
```

Source: [packages/next/src/views/Root/index.tsx:146-159].

```ts
if (!overrideAccess) {
  accessResult = await executeAccess({ disableErrors, req }, collectionConfig.access.read)
}
// Operation-level read gate.
```

Source: [packages/payload/src/collections/operations/find.ts:122-142].
**The Aha Moment:** Security is layered: route access, identity, operation access, and safe local API usage.
**Socratic Checkpoint:** 5 questions. Where is admin access checked? Where is user identity found? Where is collection read access enforced? What local API option can bypass access? What should a new server function pass into Payload operations?

How to self-grade: Strong answers cite admin redirect [packages/next/src/views/Root/index.tsx:146-159], auth strategy loop [packages/payload/src/auth/executeAuthStrategies.ts:14-38], access execution [packages/payload/src/auth/executeAccess.ts:13-42], and safe local read [packages/next/src/views/List/index.tsx:328-344].
**Connects To:** Mission 23, because security claims need tests.

### Mission 23: Write the Test That Doesn't Exist
**Tier:** Senior
**Time Estimate:** 90 minutes
**Goal:** Design a focused test for a risky untested behavior.
**The Concept:** A missing test is an undocumented contract. You write it where the contract can be proven smallest.
**Design Intent Before You Read the Code:** The method override fallback locale branch can be tested by mocking request creation before endpoint matching.
**Find It In The Code:** Open `handleEndpoints` lines 85-132 and `vitest.config.ts` lines 40-91.

```ts
if (request.method.toLowerCase() === 'post' && request.headers.get('X-Payload-HTTP-Method-Override') === 'GET') {
  // This branch rewrites POST into GET before recursively calling handleEndpoints.
}
```

Source: [packages/payload/src/utilities/handleEndpoints.ts:85-132].

```ts
include: ['packages/**/*.spec.ts'],
name: 'unit',
environment: 'node',
// A utility test beside handleEndpoints fits the unit project.
```

Source: [vitest.config.ts:40-55].
**The Aha Moment:** The best test is often the one that proves a contract before the code reaches the next layer.
**Socratic Checkpoint:** 5 questions. Which branch is risky? Why unit test instead of e2e? What would you mock? What assertion proves the bug? Where should the file live?

How to self-grade: Strong answers cite method override recursion [packages/payload/src/utilities/handleEndpoints.ts:85-132], the typo line [packages/payload/src/utilities/handleEndpoints.ts:102-107], and unit test include rules [vitest.config.ts:40-55].
**Connects To:** Mission 24, because tests become part of the repo's history.

### Mission 24: The Git History Tells a Story
**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Infer system evolution from realistic commit messages.
**The Concept:** Git history is the CMS audit log for engineering decisions.
**Design Intent Before You Read the Code:** Commit messages should point you to the likely layer and risk before you read the diff.
**Find It In The Code:** Use these messages with the listed anchors.

```text
fix(next): preserve fallback locale during REST method override
// Read handleEndpoints override logic first.

perf(ui): reduce collection list lock lookup cost
// Read findOperation lock enrichment first.

feat(ui): support saved query presets in list view
// Read renderListView preference and preset logic first.
```

Sources: [packages/payload/src/utilities/handleEndpoints.ts:85-132] [packages/payload/src/collections/operations/find.ts:233-284] [packages/next/src/views/List/index.tsx:143-187].
**The Aha Moment:** A good commit message narrows the search space before you open the diff.
**Socratic Checkpoint:** 5 questions. Which package does `fix(next)` imply? Which file would `perf(ui)` likely touch here? What risk does query preset support create? What message hints at DB adapter changes? What line ranges would you inspect for an auth fix?

How to self-grade: Strong answers map message scopes to packages [CLAUDE.md:8-31], inspect route/request logic for Next fixes [packages/next/src/routes/rest/index.ts:8-48], list operation locks for performance [packages/payload/src/collections/operations/find.ts:233-284], query preferences for presets [packages/next/src/views/List/index.tsx:143-187], DB adapter factory for adapter changes [packages/payload/src/database/createDatabaseAdapter.ts:24-62], and `RootPage`/access code for auth fixes [packages/next/src/views/Root/index.tsx:146-159] [packages/payload/src/auth/executeAccess.ts:13-42].
**Connects To:** Mission 25, because durable workflow docs turn history into repeatable practice.
