# Domain Glossary

Payload's nouns, with where each is defined in code. These are also the words maintainers use in PRs — using them correctly is half of sounding fluent.

| Term | Meaning | Code location |
| --- | --- | --- |
| **Collection** | A content type + its API + admin UI + DB table/collection. Defined by a `CollectionConfig`. | [packages/payload/src/collections/config/types.ts](../../../packages/payload/src/collections/config/types.ts) |
| **Global** | A singleton document (site settings, header). Same machinery, no list. | [packages/payload/src/globals](../../../packages/payload/src/globals) |
| **Field** | Schema unit (text, relationship, array, blocks…). Fields nest; they drive DB schema, validation, and UI simultaneously. | [packages/payload/src/fields/config/types.ts](../../../packages/payload/src/fields/config/types.ts) |
| **Access (function)** | Per-operation authorization: returns `true`, `false`, or a `Where` fragment (row-level constraint). | [packages/payload/src/auth/executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42) |
| **Hook** | Lifecycle callback at collection or field level: `beforeValidate`, `beforeChange`, `afterChange`, `afterRead`, `beforeOperation`… | wired through e.g. [create.ts#L182-L244](../../../packages/payload/src/collections/operations/create.ts#L182-L244) |
| **Operation** | The framework's use-case functions (`create`, `find`, `login`…). All three APIs (REST/GraphQL/Local) call the same operations. | [packages/payload/src/collections/operations](../../../packages/payload/src/collections/operations) |
| **Local API** | Calling operations directly from server code: `payload.find({...})`. Defaults to `overrideAccess: true` — trusted context. | [packages/payload/src/collections/operations/local](../../../packages/payload/src/collections/operations/local) |
| **`overrideAccess`** | Flag that skips access functions entirely. Local API default; REST/GraphQL always pass `false`. | checked at [create.ts#L155-L157](../../../packages/payload/src/collections/operations/create.ts#L155-L157) |
| **`req` (PayloadRequest)** | Request context: `user`, `locale`, `transactionID`, `payload`, i18n. Carries the transaction — passing `req` through is what keeps writes atomic. | [packages/payload/src/types](../../../packages/payload/src/types) |
| **Draft / Version** | With `versions.drafts` on, saves write to a versions table; `_status` distinguishes `draft`/`published`. | [packages/payload/src/versions/saveVersion.ts#L64-L126](../../../packages/payload/src/versions/saveVersion.ts#L64-L126) |
| **Autosave** | Draft mode where the latest version row is updated in place instead of inserting a new one. | [saveVersion.ts#L73-L84](../../../packages/payload/src/versions/saveVersion.ts#L73-L84) |
| **Job / Task / Workflow / Queue** | Background work. Tasks are units; workflows compose them; queues partition them; the runner is triggered by endpoint or autorun. | [packages/payload/src/queues](../../../packages/payload/src/queues) |
| **Auth collection** | A collection with `auth: true` — gets login/logout/refresh endpoints, password hashing, lockout, API keys. | [packages/payload/src/auth](../../../packages/payload/src/auth) |
| **Auth strategy** | Pluggable way to resolve `req.user`: local JWT, API key, or custom. | [packages/payload/src/auth/strategies](../../../packages/payload/src/auth/strategies) |
| **Sessions (`useSessions`)** | JWTs carry a session id (`sid`) checked against a `sessions` array on the user — enables server-side revocation. | [jwt.ts#L104-L114](../../../packages/payload/src/auth/strategies/jwt.ts#L104-L114) |
| **Upload collection** | Collection with `upload` enabled: file intake, image sizes, mime validation, static file serving. | [packages/payload/src/uploads](../../../packages/payload/src/uploads) |
| **Locked documents** | System collection `payload-locked-documents` preventing concurrent admin edits. | [packages/payload/src/locked-documents](../../../packages/payload/src/locked-documents) |
| **Preferences** | System collection storing per-user admin UI state. | [packages/payload/src/preferences](../../../packages/payload/src/preferences) |
| **Form state** | The admin UI's server-computed description of every field (value, validity, permissions), rebuilt via server function on change. | [packages/ui/src/utilities/buildFormState.ts#L88](../../../packages/ui/src/utilities/buildFormState.ts#L88) |
| **Import map** | Generated registry mapping config-referenced component paths to real modules (RSC can't serialize functions). | [test/generateImportMap.ts](../../../test/generateImportMap.ts), `app/(payload)/admin/importMap.js` in projects |
| **Adapter** | Swappable implementation behind a contract: `payload.db.*`, email, storage. | [packages/payload/src/database/types.ts](../../../packages/payload/src/database/types.ts) |
| **Sanitized config** | The compiled config after defaults, system collections, and validation are applied at init. | [packages/payload/src/config/sanitize.ts](../../../packages/payload/src/config/sanitize.ts) |
| **Trash** | Soft delete (`deletedAt`); reads append a non-trashed filter unless `trash: true`. | [appendNonTrashedFilter](../../../packages/payload/src/utilities/appendNonTrashedFilter.ts), used at [find.ts#L157-L162](../../../packages/payload/src/collections/operations/find.ts#L157-L162) |
| **Join field** | Reverse-relationship field resolved at query time; sanitized per access at [find.ts#L169-L174](../../../packages/payload/src/collections/operations/find.ts#L169-L174). | [packages/payload/src/database/sanitizeJoinQuery.ts](../../../packages/payload/src/database/sanitizeJoinQuery.ts) |
| **Locale / fallback locale** | Localized fields store per-locale values; reads resolve `locale` with `fallbackLocale`. | [packages/payload/src/utilities (localization helpers)](../../../packages/payload/src/utilities) |

## Confusables

- **Version vs draft**: every draft is a version row, but published saves also snapshot a version. `_status` lives on the version data.
- **Access vs permissions**: access functions are the source of truth; "permissions" ([getAccessResults.ts](../../../packages/payload/src/auth/getAccessResults.ts)) are the *evaluated result* shipped to the admin UI to hide buttons. Hiding a button is UX, not security.
- **`overrideAccess` vs `disableErrors`**: the first skips authz; the second makes a denial return `false`/empty instead of throwing `Forbidden` ([executeAccess.ts#L25-L29](../../../packages/payload/src/auth/executeAccess.ts#L25-L29)).
- **Collection hooks vs field hooks**: both exist for the same lifecycle moments; field hooks run inside the field-tree walkers ([fields/hooks](../../../packages/payload/src/fields/hooks)).
- **`payload.db` vs Local API**: `payload.db.create` skips hooks, access, versions — adapter-level. `payload.create` is the full operation. Calling the former when you meant the latter silently drops business rules.

**Drill**: for five terms, find one *usage* (not the definition) elsewhere in the repo. Strong answers cite a file that consumes the concept, e.g. `trash` consumed in [login.ts#L199-L204](../../../packages/payload/src/auth/operations/login.ts#L199-L204).
