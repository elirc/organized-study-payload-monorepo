# Architectural Cartographer

This suite is a top-down onboarding map for the Payload monorepo. It teaches how the system is shaped before asking you to chase individual details: the repo is a pnpm/Turbo workspace, the generated Next app routes live in `app/`, the core CMS behavior lives in `packages/payload/src`, the admin UI lives in `packages/ui/src`, and the Next integration lives in `packages/next/src` [package.json:1-10] [pnpm-workspace.yaml:1-13] [CLAUDE.md:5-31].

Use it in this order:

1. `00-reading-map.md`: build the mental model and choose the first files to read.
2. `01-junior-engineer.md`: learn setup, folders, entry points, React components, and simple routes.
3. `02-mid-level-engineer.md`: trace state, contracts, API flow, and a full-stack list-view feature.
4. `03-senior-engineer.md`: critique the architecture, security posture, performance, tests, and ownership plan.
5. `04-reference-suite.md`: keep as a working reference when reviewing, debugging, or explaining the repo.

How to use checkpoints:

- Answer each question without looking at the self-grade notes.
- Then compare your answer against the rubric immediately below it.
- A strong answer cites exact files and line ranges, because this codebase rewards evidence over vibes.

This suite deliberately uses one representative path as the teaching spine: the admin collection list view. That path crosses generated Next routing, admin route resolution, request initialization, permissions, query state, database reads, and client rendering [app/(payload)/admin/[[...segments]]/page.tsx:19-24] [packages/next/src/views/Root/index.tsx:39-69] [packages/next/src/views/List/index.tsx:84-153] [packages/ui/src/views/List/index.tsx:40-122].
