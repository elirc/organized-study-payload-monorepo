# Validation, Auth & Permissions

## The validation layers, mapped

A request's data passes up to five distinct gates. Naming them precisely is a senior signal.

| # | Layer | Where | What it rejects |
| --- | --- | --- | --- |
| 1 | Transport parsing | [handleEndpoints.ts#L134-L182](../../../packages/payload/src/utilities/handleEndpoints.ts#L134-L182) | Unknown routes, malformed bodies |
| 2 | Operation input checks | e.g. [login.ts#L123-L155](../../../packages/payload/src/auth/operations/login.ts#L123-L155) | Missing email/username/password → `ValidationError` with per-field paths |
| 3 | Query-path validation | [validateQueryPaths](../../../packages/payload/src/database/queryValidation/validateQueryPaths.ts) via [find.ts#L179-L208](../../../packages/payload/src/collections/operations/find.ts#L179-L208) | Filtering/sorting on nonexistent or unreadable fields |
| 4 | Field validation | field walkers, e.g. `beforeChange` ([create.ts#L233-L244](../../../packages/payload/src/collections/operations/create.ts#L233-L244)); per-type validators + custom `validate` fns; drafts may skip (L243) | Type/shape/custom-rule violations |
| 5 | Access control | [executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42) at operation level; field-level access inside walkers | Unauthorized operations/rows/fields |

## Authentication: who are you

`createPayloadRequest` runs the collection's **auth strategies** in order until one yields a user ([executeAuthStrategies.ts](../../../packages/payload/src/auth/executeAuthStrategies.ts)):

- **local-jwt** ([jwt.ts#L77-L133](../../../packages/payload/src/auth/strategies/jwt.ts#L77-L133)): cookie/`Authorization` token → `jwtVerify` → load user fresh from DB → optional session check (`sid` ∈ `user.sessions`, L104-114). Loading the user per request means *disabling* a user takes effect immediately — a deliberate latency-for-safety trade.
- **api-key** ([strategies/apiKey.ts](../../../packages/payload/src/auth/strategies/apiKey.ts)): `Authorization: <collection> API-Key <key>` for machine callers.
- Password storage: salted pbkdf2 via [auth/crypto.ts](../../../packages/payload/src/auth/crypto.ts) (*read it — interviewers love "how do you store passwords"; answer from the file, and note pbkdf2 vs bcrypt/argon2 tradeoffs*).
- Lockout: `maxLoginAttempts`/`lockUntil` ([login.ts#L224-L243](../../../packages/payload/src/auth/operations/login.ts#L224-L243), [isUserLocked.ts](../../../packages/payload/src/auth/isUserLocked.ts)) with a documented ownership rule (L52-56).

## Authorization: what may you do

The kernel is 30 lines — [executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42):

1. If an access function exists: run it. Falsy → `Forbidden` (unless `disableErrors`). Truthy `Where` → becomes a row filter.
2. **If no access function exists: any logged-in user passes (L34-36).** Default-open-for-authenticated. Every collection without explicit access config gives all users full CRUD. Fine for single-team CMS; a trap for multi-tenant apps.

Row-level security = the `Where` return, AND-ed with the user's query at [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22). Field-level access = `access: { read, update }` per field, enforced in walkers. Admin-UI "permissions" ([getAccessResults.ts](../../../packages/payload/src/auth/getAccessResults.ts)) are the *rendered* result — UX, not enforcement.

## The `overrideAccess` boundary — what juniors miss vs what seniors check

- Local API defaults to `overrideAccess: true` (trusted server context). Every access check in operations is wrapped in `if (!overrideAccess)` ([create.ts#L155-L157](../../../packages/payload/src/collections/operations/create.ts#L155-L157), [find.ts#L124](../../../packages/payload/src/collections/operations/find.ts#L124)).
- **Junior misses**: a custom endpoint or server component calling `payload.find({ collection })` runs with *access control off* and returns other users' data. The repo's own CLAUDE.md marks this as the canonical vulnerability and mandates `overrideAccess: false, user` ([CLAUDE.md](../../../CLAUDE.md), Admin Panel patterns).
- **Senior checks**: grep any custom endpoint/server function for Local API calls; verify `overrideAccess: false` + `user` present; verify hooks that elevate privileges do so intentionally and narrowly.
- IDOR framing: Payload has no per-route ownership checks to forget — *if* access functions encode ownership (`{ owner: { equals: user.id } }`) and nobody bypasses them. The bypass flag is the IDOR vector here. Tests proving row/field isolation: [test/access-control/int.spec.ts](../../../test/access-control/int.spec.ts) (`fullyRestrictedSlug`, `hiddenFieldsSlug`, `relyOnRequestHeadersSlug`...).

## CSRF & cookies

Auth cookie is HttpOnly ([cookies.ts#L92-L98](../../../packages/payload/src/auth/cookies.ts#L92-L98)); `secure` is forced when `SameSite=None` (L50). CSRF protection comes from a **CORS/CSRF allowlist** in config (`csrf` option — [packages/payload/src/config/types.ts](../../../packages/payload/src/config/types.ts), search `csrf`) checked when authenticating cookie-bearing requests; JWT-in-header callers are inherently CSRF-immune. *Verify the enforcement point yourself in [packages/payload/src/auth](../../../packages/payload/src/auth) (search `csrf`) — good annotation drill; labeled inferred here.*

## Drill

Write the access config for a multi-tenant `notes` collection: users CRUD their own notes; admins everything; nobody else anything. Then answer: (a) what happens on `GET /api/notes` for an anonymous user, (b) for a user with zero notes, (c) what does `payload.find({ collection: 'notes' })` in a server function return with no options?

Self-grade — Basic: correct access functions. Solid: (a) `Forbidden` thrown by executeAccess L38-40 vs (b) empty page — you can explain the difference. Strong: (c) *everything, all tenants* — and you cite `overrideAccess` default plus the CLAUDE.md rule, and mention `disableErrors` turning (a) into an empty page for list views.

## Interview angle

- "Authn vs authz?" → strategy pipeline vs access functions, with anchors. → [08-interview-prep/03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q1–Q4.
- "How do you prevent IDOR?" → ownership constraints in the query layer + the one bypass flag to audit.
- "Where should validation live?" → the five-layer table, and why server-side field validation is the single source of truth ([02-stack](../02-stack-and-language-mastery/02-framework-mental-models.md)).
