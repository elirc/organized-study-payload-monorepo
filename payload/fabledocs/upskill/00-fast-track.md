# Fast Track — One Weekend in Payload

Goal: by Sunday night you can run the CMS, trace a request from the admin UI to the database, explain Payload's access-control model aloud, and have made one safe change with a passing test.

## 1. Install and run (Saturday morning)

All commands run from the repo root. Node **>= 24.15.0** and pnpm **^10.27.0** required ([package.json](../../package.json)).

| Command | What it does | Status |
| --- | --- | --- |
| `pnpm install` | Install workspace deps | **inferred** (from CLAUDE.md / package.json) |
| `pnpm run build:core` | Turbo-build core packages (excludes plugins/storage) | **inferred** |
| `pnpm run dev` | Dev server against `test/_community/config.ts`, in-memory MongoDB | **inferred** |
| `pnpm run dev fields` | Same, but loads `test/fields/config.ts` | **inferred** |
| `pnpm run dev:postgres` | Dev server on Postgres (Docker: `pnpm docker:start`) | **inferred** |
| `pnpm run test:int _community` | One integration suite (Vitest) | **inferred** |

Dev auto-login is enabled by default with `dev@payloadcms.com` / `test` ([CLAUDE.md](../../CLAUDE.md), "Development Environment"). Open `http://localhost:3000/admin`.

> The dev app is not an example project — it boots a tiny Payload config from a `test/*` directory. That is the repo's key trick: every feature has its own miniature CMS in [test/](../../test) used by both the dev server and the test runner.

## 2. First 10 files to open, in order

1. [test/_community/config.ts](../../test/_community/config.ts) — a whole CMS in ~50 lines. Everything else exists to serve configs like this.
2. [packages/payload/src/index.ts](../../packages/payload/src/index.ts) — the `payload` object: `create/find/update/delete` Local API, `payload.db`, `payload.config`.
3. [packages/payload/src/collections/operations/create.ts](../../packages/payload/src/collections/operations/create.ts#L64-L120) — one operation end to end: transaction → hooks → access → files → db → version → email.
4. [packages/payload/src/auth/executeAccess.ts](../../packages/payload/src/auth/executeAccess.ts#L13-L42) — the entire authorization kernel in 30 lines.
5. [packages/payload/src/collections/operations/find.ts](../../packages/payload/src/collections/operations/find.ts#L118-L162) — how an access result becomes a `where` filter.
6. [packages/next/src/routes/rest/index.ts](../../packages/next/src/routes/rest/index.ts#L8-L61) — the single Next.js catch-all that serves the whole REST API.
7. [packages/payload/src/utilities/handleEndpoints.ts](../../packages/payload/src/utilities/handleEndpoints.ts#L63-L182) — the hand-rolled router behind it.
8. [packages/payload/src/auth/strategies/jwt.ts](../../packages/payload/src/auth/strategies/jwt.ts#L77-L133) — how a cookie becomes `req.user`.
9. [packages/payload/src/utilities/initTransaction.ts](../../packages/payload/src/utilities/initTransaction.ts#L9-L35) — request-scoped transactions.
10. [test/access-control/int.spec.ts](../../test/access-control/int.spec.ts#L1-L50) — how this repo tests; the `initPayloadInt` pattern.

## 3. Trace two flows (Saturday afternoon)

Do these with the code open, writing each step down. Full versions with trace tables: [01-codebase-cartography/05-key-flows.md](01-codebase-cartography/05-key-flows.md).

**Flow A — REST create**: `POST /api/posts` → catch-all route ([packages/next/src/routes/rest/index.ts#L8-L48](../../packages/next/src/routes/rest/index.ts#L8-L48)) → `handleEndpoints` routes by URL segment → `createOperation` ([create.ts#L64](../../packages/payload/src/collections/operations/create.ts#L64)) → `initTransaction` (L73) → access check (L155-157) → `beforeValidate`/`beforeChange` hooks (L182-244) → `payload.db.create` (L312-317) → version snapshot (L334-346) → `afterRead` shaping (L368-399).

**Flow B — Login**: `POST /api/users/login` → `loginOperation` ([login.ts#L71](../../packages/payload/src/auth/operations/login.ts#L71)) → input sanitization (L113-118) → user lookup (L206-210) → lockout check (L57-69) → password verify (L221) → failed attempts increment (L226-243) → JWT signed and set as HttpOnly cookie.

**Pause-and-predict** before opening each file: Where does validation happen? Where could this fail with a 403 vs 500? Then check.

## 4. One small safe change + one test (Sunday)

- Add a field to [test/_community/collections/Posts/index.ts](../../test/_community/collections/Posts/index.ts) (e.g. a `summary: { type: 'textarea' }` field), restart `pnpm run dev`, watch it appear in the admin UI, create a doc through the UI and again through REST.
- Run `pnpm run test:int _community` (**inferred**) and confirm green before/after.
- Revert when done — the change is a learning exercise, not a contribution.

## 5. Teach-back (Sunday night)

Explain aloud, as if to an interviewer, in under three minutes: *"Payload turns one config object into a database schema, three APIs (REST/GraphQL/Local), and an admin panel. Authorization is a per-collection function that returns `true`, `false`, or a query fragment which is AND-ed into every database read. Writes run inside a request-scoped transaction carried on `req`. The Local API can bypass access control — that's a feature for server code and a foot-gun in custom endpoints."*

If you can say that and point at [executeAccess.ts](../../packages/payload/src/auth/executeAccess.ts#L13-L42) and [combineQueries.ts](../../packages/payload/src/database/combineQueries.ts#L8-L22) as evidence, the weekend worked.

## What the fast path skips

Versions/drafts internals, the Lexical rich-text editor, the Drizzle adapter internals, the job queue, uploads/image processing, GraphQL, localization, and all of the drills. That's the other seven-plus weeks.
