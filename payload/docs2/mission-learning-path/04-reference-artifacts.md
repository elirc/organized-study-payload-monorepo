# Mission 25: Write the Docs That Don't Exist

## Doc 1: Junior Onboarding Checklist

- Confirm Node `v24.15.0` and pnpm `10.27.0` [`.node-version`:1-1] [package.json:242-242].
- Run `pnpm install`, then `pnpm run build:core`, then `pnpm run dev` [CLAUDE.md:33-38] [package.json:21-22] [package.json:76-83].
- Start needed databases with Docker helpers when using MongoDB/Postgres paths [package.json:85-87] [`.env.example`:1-22].
- Log in with dev credentials if auto-login is disabled: `dev@payloadcms.com` / `test` [test/credentials.ts:1-5] [test/buildConfigWithDefaults.ts:160-167].
- First PR checklist: do not edit generated app files [app/(payload)/api/[...slug]/route.ts:1-2], preserve access flags [packages/next/src/views/List/index.tsx:328-344], and add the smallest proving test [vitest.config.ts:40-105].

## Doc 2: Architecture Guide For New Engineers

Navigate by layer:

- Route entry: `app/(payload)` generated files [app/(payload)/admin/[[...segments]]/page.tsx:1-24] [app/(payload)/api/[...slug]/route.ts:1-10].
- Framework adapter: `packages/next/src/routes` and `packages/next/src/views` [packages/next/src/routes/rest/index.ts:8-48] [packages/next/src/views/Root/index.tsx:39-359].
- Client UI: `packages/ui/src/views`, `forms`, `providers`, and `hooks` [packages/ui/src/views/List/index.tsx:40-352] [packages/ui/src/forms/Form/index.tsx:60-177] [packages/ui/src/providers/ListQuery/index.tsx:20-186].
- Core operations: `packages/payload/src/collections/operations` [packages/payload/src/collections/operations/find.ts:60-222] [packages/payload/src/collections/operations/create.ts:64-244].
- Database adapters: `packages/db-*` plus adapter factory [packages/payload/src/database/createDatabaseAdapter.ts:24-62].

## Doc 3: Code Review Checklist

- Identify owner layer before judging the diff [CLAUDE.md:5-31].
- Check generated files are not modified unless regeneration is intended [app/(payload)/api/[...slug]/route.ts:1-2].
- Check user-facing local API calls preserve `overrideAccess: false`, `req`, and user context [packages/next/src/views/List/index.tsx:328-344].
- Check REST handlers return through dispatcher/header patterns [packages/payload/src/utilities/handleEndpoints.ts:264-273].
- Check list changes preserve forced selects [packages/next/src/views/List/index.tsx:257-280].
- Check form changes preserve invalid-state cleanup [packages/ui/src/forms/Form/index.tsx:321-360].
- Check tests map to the smallest useful layer [vitest.config.ts:40-105].

## Doc 4: Debugging Playbook

Admin list bug:

1. Verify route segments in `RootPage` [packages/next/src/views/Root/index.tsx:64-95].
2. Verify auth/permissions from `initReq` [packages/next/src/utilities/initReq.ts:47-116].
3. Verify query/preset merge in `renderListView` [packages/next/src/views/List/index.tsx:134-230].
4. Verify `req.payload.find` args [packages/next/src/views/List/index.tsx:328-344].
5. Verify operation access and DB call [packages/payload/src/collections/operations/find.ts:122-222].
6. Verify client provider state [packages/ui/src/providers/ListQuery/index.tsx:165-186].

REST bug:

1. Verify method export [app/(payload)/api/[...slug]/route.ts:6-10].
2. Verify Next path formatting [packages/next/src/routes/rest/index.ts:34-45].
3. Verify request creation and route matching [packages/payload/src/utilities/handleEndpoints.ts:134-239].
4. Verify thin handler args [packages/payload/src/collections/endpoints/find.ts:10-38].

## Doc 5: Change Playbook

1. Branch from current worktree state and inspect `git status` first.
2. Locate route entry but avoid editing generated files [app/(payload)/admin/[[...segments]]/page.tsx:1-24].
3. Locate server owner: often `packages/next/src/views/*` for admin views or `packages/payload/src/collections/operations/*` for domain logic [packages/next/src/views/List/index.tsx:84-153] [packages/payload/src/collections/operations/find.ts:60-222].
4. Locate client owner: providers and UI components in `packages/ui/src` [packages/ui/src/views/List/index.tsx:182-352].
5. Preserve access, select narrowing, and request context [packages/next/src/views/List/index.tsx:257-280] [packages/next/src/views/List/index.tsx:328-344].
6. Add or update focused tests using Vitest project boundaries [vitest.config.ts:40-105].
7. Run targeted test script, then broader script if risk warrants it [package.json:145-159].

## Doc 6: Senior Ownership Notes

Monitor:

- Request normalization in `handleEndpoints` because it affects every REST route [packages/payload/src/utilities/handleEndpoints.ts:63-283].
- Admin access in `RootPage` because it gates the admin [packages/next/src/views/Root/index.tsx:146-159].
- Local API access flags because they can bypass collection access [packages/next/src/views/List/index.tsx:328-344] [packages/payload/src/collections/operations/find.ts:122-142].
- Adapter factory type debt because it is central infrastructure [packages/payload/src/database/createDatabaseAdapter.ts:18-62].

Improve:

- Add unit coverage for method override fallback locale [packages/payload/src/utilities/handleEndpoints.ts:96-107].
- Optimize lock lookup if list performance reports point there [packages/payload/src/collections/operations/find.ts:280-284].
- Strengthen `usePayloadAPI` typing [packages/ui/src/hooks/usePayloadAPI.ts:11-27].

Leave alone unless required:

- Generated route files, because comments warn they can be rewritten [app/(payload)/api/[...slug]/route.ts:1-2].
- Broad folder reshuffles, because package boundaries are already explicit [CLAUDE.md:5-31].

## Doc 7: Interview Walkthrough

Practice answer:

"I worked in a Payload CMS monorepo. Generated Next app routes were intentionally tiny: the admin page delegated to `RootPage`, and REST methods delegated to `@payloadcms/next/routes` [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [app/(payload)/api/[...slug]/route.ts:3-10]. `RootPage` resolved route segments, initialized request/auth/permissions, selected the correct view, and rendered it inside a template [packages/next/src/views/Root/index.tsx:39-159] [packages/next/src/views/Root/index.tsx:276-359]. For collection lists, the server view merged preferences and filters, selected only needed fields, called `req.payload.find` with access preserved, and passed data to a client list component [packages/next/src/views/List/index.tsx:143-153] [packages/next/src/views/List/index.tsx:257-280] [packages/next/src/views/List/index.tsx:328-344]. The core read operation enforced access, sanitized queries, called the DB adapter, and ran field hooks [packages/payload/src/collections/operations/find.ts:122-222] [packages/payload/src/collections/operations/find.ts:323-343]."

## Doc 8: Learning Resource Map

Use these outside resources only after you have traced the repo lines. The order matters: first read the local code, then use outside docs to clarify the underlying concept.

- JavaScript destructuring and spread: MDN destructuring reference, https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring
- TypeScript basics and type annotations: TypeScript Everyday Types, https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
- TypeScript modules and imports: TypeScript modules handbook, https://www.typescriptlang.org/docs/handbook/2/modules.html
- React hooks and state: React Learn, https://react.dev/learn
- Next.js route handlers: Next.js route handler docs, https://nextjs.org/docs/app/getting-started/route-handlers
- Payload concepts: Payload docs, https://payloadcms.com/docs/getting-started/what-is-payload

Example study loop:

1. Read the local code and write the confusing syntax exactly.
2. Decide whether the confusion is JavaScript, TypeScript, React, Next, or Payload.
3. Read only the matching outside resource section.
4. Return to the local code and rewrite the line in plain English.
5. Add one sentence about why the repo uses that pattern.
