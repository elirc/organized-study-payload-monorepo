# Mission Learning Path

This suite is a training path, not a passive guide. Each mission asks you to open real files, trace real code, answer questions, and self-grade immediately. The repo is a Payload CMS monorepo with generated Next routes, a Next integration package, a UI package, a core Payload package, database adapters, and feature tests [package.json:1-10] [pnpm-workspace.yaml:1-13] [CLAUDE.md:5-31].

Recommended pacing:

- Junior missions 1-8: one or two per sitting.
- Mid-level missions 9-17: one per sitting, because these cross files.
- Senior missions 18-24: one per sitting with notes.
- Mission 25: use as a workflow reference after you have completed several missions.

How to self-grade:

- First answer from memory.
- Then inspect the exact line ranges listed.
- A strong answer names the owning layer, the data shape, and the failure mode.

This suite differs from normal documentation because every mission forces action: trace, annotate, compare, debug, review, or explain. The teaching path centers on the admin collection list and REST collection endpoints because they cross generated routes, `RootPage`, request initialization, list query state, local API calls, operation-level access, and database adapter boundaries [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [packages/next/src/views/Root/index.tsx:39-159] [packages/next/src/views/List/index.tsx:328-344] [packages/ui/src/providers/ListQuery/index.tsx:20-186] [packages/payload/src/collections/operations/find.ts:60-222].

For a larger proposal that turns these docs into an active skill-building feature set, see `../skill-improvement-feature-set-plan.md`.
