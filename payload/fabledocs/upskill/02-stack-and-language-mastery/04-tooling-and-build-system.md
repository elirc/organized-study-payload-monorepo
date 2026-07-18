# Tooling & Build System — Monorepo Mechanics

## Mental model

A monorepo build system answers three questions: *what depends on what* (graph), *what changed* (cache keys), and *what can run in parallel* (scheduling). Turbo answers them from [turbo.json](../../../turbo.json) plus each package's `package.json`. If you can read those two files, you can debug any "works locally, fails in CI" build issue.

## The pieces

| Piece | Role | Evidence |
| --- | --- | --- |
| pnpm workspaces | Links `packages/*` and `test/*` so `payload` imports resolve to local source/dist | [pnpm-workspace.yaml](../../../pnpm-workspace.yaml) |
| Turbo | Task graph + caching; run from root via `pnpm turbo` (repo rule) | [turbo.json](../../../turbo.json), scripts like `build:core` filtering out plugins ([package.json](../../../package.json)) |
| SWC + tsc | Transpile fast with SWC, type-check/emit declarations separately | per-package scripts, e.g. [packages/payload/package.json](../../../packages/payload/package.json) |
| `exports` maps | Each package declares public entry points (server vs client vs shared) | e.g. [packages/ui/package.json](../../../packages/ui/package.json) — look for `./client`, `./shared` style entries |
| eslint custom plugin | Repo-specific rules, incl. import-boundary enforcement (`payload/no-imports-from-exports-dir`) | [packages/eslint-plugin](../../../packages/eslint-plugin) |
| Changed-file discipline | Conventional Commits, squash-merge, PR title = commit | [CLAUDE.md](../../../CLAUDE.md) |

## Why the strictness exists

- **`build:core` excludes plugins/storage** ([package.json](../../../package.json)): most dev loops don't need them; the filter list *is* the dependency knowledge, written down.
- **`exports` maps are a security/correctness boundary**, not packaging trivia: they decide what code can end up in a browser bundle. The ban on `export *` and the `exports/client` import rule ([CLAUDE.md](../../../CLAUDE.md)) prevent server-only code (and its env access) leaking client-side — a prod-build-only failure class.
- **Generated artifacts** (types, import maps, GraphQL schemas — [test/generateTypes.ts](../../../test/generateTypes.ts), [test/generateImportMap.ts](../../../test/generateImportMap.ts), [test/generateGraphQLSchema.ts](../../../test/generateGraphQLSchema.ts)) are outputs. Hand-editing one is the monorepo equivalent of editing `dist/`.

## Debugging build failures — the senior checklist

1. Which task failed, in which package? (Turbo prints the task id, e.g. `@payloadcms/ui#build`.)
2. Is it a **stale cache** issue? Repro with `--force` (`build:core:force` exists for this).
3. Is it an **ordering** issue? Check the task's `dependsOn` in [turbo.json](../../../turbo.json).
4. Is it **dev/prod divergence**? RSC boundary issues need `pnpm dev:prod <suite>` per [CLAUDE.md](../../../CLAUDE.md).
5. Is a **workspace resolving to dist instead of src** (or vice versa)? Check `tsconfig.base.json` path mappings vs package `exports`.

## Drills

1. Run `pnpm run build:ui` (**inferred**) and read the emitted task list. Which packages built before `@payloadcms/ui`, and where is that order declared?
2. Open [packages/ui/package.json](../../../packages/ui/package.json) and list its export entry points. Which ones would you expect to carry `'use client'` code?
3. Find the eslint rule that stops non-server files importing from `exports/` dirs ([packages/eslint-plugin](../../../packages/eslint-plugin)); explain in one sentence what bug it prevents.

Self-grade — Basic: you can name the three questions a build system answers. Solid: you can trace a task failure to its package and cache state. Strong: you can explain the exports-map-as-boundary idea and connect it to the RSC bundling rules.

## Interview angle

1. *"How does build caching work in a monorepo?"* → inputs-hash → cached outputs; poisoned caches and `--force`; cite Turbo filters. → [08-interview-prep/01-js-ts-node-deep-dive.md](../08-interview-prep/01-js-ts-node-deep-dive.md) Q12.
2. *"How do you prevent server code leaking into client bundles?"* → exports maps + lint enforcement + prod-mode tests (Q13, and frontend Q7).
3. *"Monorepo vs polyrepo?"* → atomic cross-cutting changes vs CI time/build complexity; this repo ships 40+ packages in lockstep — versioning strategy is the hidden cost.
