# Mission Learning Path Journal

## Mission Design Rationale

The missions are ordered from "find the heartbeat" to "own the architecture." The first missions identify entry points, folder ownership, basic TypeScript contracts, small React components, and simple backend routes. Later missions force you to trace state, middleware, full API contracts, server/client composition, performance, security, and missing tests. This order mirrors how a senior engineer reads unfamiliar code: first identify the doors, then trace one path end to end, then critique the path under change pressure.

## Why These Code Paths Were Chosen

- The generated admin page is the clearest frontend entry because it delegates directly to `RootPage` [app/(payload)/admin/[[...segments]]/page.tsx:1-24].
- The generated API route is the clearest backend entry because it delegates every HTTP method to `@payloadcms/next/routes` [app/(payload)/api/[...slug]/route.ts:1-10].
- `RootPage` is the admin route brain because it resolves collection/global route segments, initializes requests, checks access, and renders the selected view [packages/next/src/views/Root/index.tsx:39-159] [packages/next/src/views/Root/index.tsx:276-359].
- `renderListView` is a realistic server feature because it combines permissions, preferences, query presets, selected columns, and `req.payload.find` [packages/next/src/views/List/index.tsx:126-153] [packages/next/src/views/List/index.tsx:257-280] [packages/next/src/views/List/index.tsx:328-344].
- `DefaultListView`, `ListQueryProvider`, `Form`, `useField`, and `usePayloadAPI` are good UI training anchors because they show client state, providers, field validation, and API effects [packages/ui/src/views/List/index.tsx:40-122] [packages/ui/src/providers/ListQuery/index.tsx:20-186] [packages/ui/src/forms/Form/index.tsx:60-177] [packages/ui/src/forms/useField/index.tsx:27-180] [packages/ui/src/hooks/usePayloadAPI.ts:29-110].
- `handleEndpoints`, `findHandler`, `createHandler`, `findOperation`, and `createOperation` are good backend training anchors because they show request normalization, route matching, thin handlers, and operation phases [packages/payload/src/utilities/handleEndpoints.ts:63-76] [packages/payload/src/collections/endpoints/find.ts:10-38] [packages/payload/src/collections/endpoints/create.ts:11-46] [packages/payload/src/collections/operations/find.ts:60-222] [packages/payload/src/collections/operations/create.ts:64-244].

## What Skill Each Tier Develops

- Junior: locate entry points, name owners, explain one file at a time, read simple components and handlers.
- Mid-level: trace state across server and client, connect query state to data fetching, evaluate diffs, understand middleware.
- Senior: infer decisions, find failure modes before tests fail, audit security/performance, write missing tests, tell the system story.

## What A Senior Engineer Would Do Differently At Checkpoints

A senior answer includes evidence. For example, instead of saying "the list view fetches posts," a senior says "`renderListView` calls `req.payload.find` with `collection`, `select`, `sort`, `where`, `overrideAccess: false`, `req`, and `user` [packages/next/src/views/List/index.tsx:328-344]." The difference is that the senior answer can survive review pressure.
