# Runtime & Tooling Map

## Toolchain

| Concern | Tool | Where |
| --- | --- | --- |
| Package manager | pnpm ^10.27.0, workspaces `packages/*` + `test/*` | [package.json](../../../package.json), [pnpm-workspace.yaml](../../../pnpm-workspace.yaml) |
| Node | >= 24.15.0 | [package.json](../../../package.json) `engines` |
| Build orchestration | Turbo (`pnpm run build:core`, `build:all`, per-package `build:<name>`) | [turbo.json](../../../turbo.json), scripts in root package.json |
| Compiler | TypeScript (strict) with SWC; base config + path mappings | [tsconfig.base.json](../../../tsconfig.base.json) |
| Lint/format | ESLint flat config + custom plugin, Prettier | [eslint.config.js](../../../eslint.config.js), [packages/eslint-plugin](../../../packages/eslint-plugin) |
| Unit/integration tests | Vitest (`test:int`, `test:unit`) | [vitest.config.ts](../../../vitest.config.ts), per-suite `int.spec.ts` |
| Type tests | tstyche (`test:types`) | [tstyche.config.json](../../../tstyche.config.json) |
| E2E | Playwright (`test:e2e[:headed|:debug]`) | per-suite `e2e.spec.ts` |
| CI | GitHub Actions | [.github/workflows](../../../.github/workflows) |
| Release | semantic-release-style config + releaser tool | [release.config.js](../../../release.config.js), [tools](../../../tools) |
| Error reporting (dev app) | Sentry | [sentry.server.config.ts](../../../sentry.server.config.ts) |

All commands below are **inferred** from [package.json](../../../package.json) and [CLAUDE.md](../../../CLAUDE.md) — not executed while authoring these docs. Full list: [09-reference/command-cheatsheet.md](../09-reference/command-cheatsheet.md).

## The dev loop

```
pnpm install
pnpm run build:core          # build engine packages once
pnpm run dev [suite]         # Next dev server, config from test/<suite>/config.ts
                             # default suite: _community; MongoDB in-memory
pnpm run dev:postgres        # or PAYLOAD_DATABASE=postgres, docker via pnpm docker:start
pnpm run test:int <suite>    # Vitest integration tests for one suite
pnpm run lint                # eslint across packages
```

Dev auto-login: `dev@payloadcms.com` / `test` — implemented as the `autoLogin` fallback inside the JWT strategy ([jwt.ts#L14-L72](../../../packages/payload/src/auth/strategies/jwt.ts#L14-L72)); disable with `--no-auto-login`.

The root [app/](../../../app) directory is the dev harness's Next.js app; [test/dev.ts](../../../test/dev.ts) wires the chosen suite config into it. **This is the repo's most unusual convention**: `test/*` directories are simultaneously dev fixtures, integration tests, and reproduction environments.

## Runtime boundaries

| Boundary | What runs there | Sharp edge |
| --- | --- | --- |
| **Browser** | Client components from [packages/ui](../../../packages/ui) (`'use client'`), live-preview SDKs | Must not import server-only modules; hence the `exports/client` barrels and the RSC bundling rules in [CLAUDE.md](../../../CLAUDE.md) |
| **Next server (Node)** | RSC rendering, route handlers, operations, DB drivers | The only place `payload.db` and secrets exist |
| **Server functions** | Admin UI mutations like form-state building ([buildFormState.ts#L60](../../../packages/ui/src/utilities/buildFormState.ts#L60)) | They are network endpoints — must re-check auth (`canAccessAdmin`, L67) |
| **Workers/cron** | Job runner via `GET /api/payload-jobs/run` ([run.ts#L11](../../../packages/payload/src/queues/endpoints/run.ts#L11)) or in-process autorun | Serverless = no resident worker; cron caller must be authorized |
| **Build time** | Type generation (`payload-types.ts`), import-map generation, GraphQL schema gen ([test/generateTypes.ts](../../../test/generateTypes.ts) etc.) | Generated files are outputs — never hand-edit |

## Environment variables (high level, no secrets)

- `PAYLOAD_SECRET` — signs JWTs (used via `payload.secret` in [jwt.ts#L93](../../../packages/payload/src/auth/strategies/jwt.ts#L93)). Rotating it invalidates all tokens.
- `DATABASE_URI` / `POSTGRES_URL` etc. — adapter connection strings (per test suite / template).
- `PAYLOAD_DATABASE` — dev-harness switch (mongodb/postgres/sqlite), see [test/dbAdapters.ts](../../../test/dbAdapters.ts).
- `PAYLOAD_PUBLIC_DISABLE_AUTO_LOGIN` — dev auto-login toggle.

## Interview angle

1. *"What does a monorepo buy you, and what does it cost?"* — atomic cross-package changes and one CI, versus build orchestration complexity (Turbo), long CI, and the temptation of hidden coupling. Point at the per-package `build:*` scripts as the mitigation.
2. *"How do you keep server code out of client bundles in an RSC app?"* — explicit `exports` maps, `'use client'` boundaries, no barrel `export *` (repo rule in [CLAUDE.md](../../../CLAUDE.md)); production behaves differently from dev, hence `pnpm dev:prod` testing.
3. *"Where would background jobs run on serverless?"* — no resident process; a cron hits an HTTP endpoint; that endpoint must be access-controlled ([run.ts#L24-L35](../../../packages/payload/src/queues/endpoints/run.ts#L24-L35)).

**Drill**: run `pnpm run dev fields`, find which config file loaded, and name the database it used without reading docs (check the console output). Basic: you find `test/fields/config.ts`. Strong: you can explain how [test/dev.ts](../../../test/dev.ts) selected it.
