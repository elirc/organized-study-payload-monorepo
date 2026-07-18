# Security Checklist

Threat-by-threat, mapped to real code. Payload's job is to be secure *by default* and configurable; your job (as app dev or reviewer) is to know where each default lives and what disables it. Responsible disclosure: [SECURITY.md](../../../SECURITY.md).

| Threat | Where this repo handles it | What to check in review |
| --- | --- | --- |
| **Authorization bypass** | `executeAccess` at every operation ([executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42)); row filters via [combineQueries.ts](../../../packages/payload/src/database/combineQueries.ts#L8-L22) | Any `overrideAccess: true` (or defaulted) reachable from user input — the canonical foot-gun ([CLAUDE.md](../../../CLAUDE.md)) |
| **IDOR** | Ownership expressed as `Where` constraints; by-ID reads merge constraint + id | New endpoints taking IDs: does an access function actually scope them? |
| **Default-open collections** | No access config → any *authenticated* user gets full CRUD ([executeAccess.ts#L34-L36](../../../packages/payload/src/auth/executeAccess.ts#L34-L36)) | Every new collection ships explicit `access` |
| **Password storage** | Salted pbkdf2 ([auth/crypto.ts](../../../packages/payload/src/auth/crypto.ts)) | Never log/return password fields; check `hiddenFields` tests ([test/access-control](../../../test/access-control)) |
| **Brute force** | `maxLoginAttempts`/`lockUntil` ([login.ts#L224-L243](../../../packages/payload/src/auth/operations/login.ts#L224-L243)); enumeration-safe identical errors (L62-64, L242) | Custom login surfaces reusing these, not reimplementing |
| **Session revocation** | JWT carries `sid` checked against DB `sessions` ([jwt.ts#L104-L114](../../../packages/payload/src/auth/strategies/jwt.ts#L104-L114)) | `useSessions` not disabled without reason |
| **Cookies/CSRF** | HttpOnly cookie ([cookies.ts#L92-L98](../../../packages/payload/src/auth/cookies.ts#L92-L98)); `Secure` forced with `SameSite=None` (L50); CSRF origin allowlist in config (search `csrf` in [config/types.ts](../../../packages/payload/src/config/types.ts)) | Cross-domain deploys: allowlist tight, no wildcard origins |
| **SSRF** | [safeFetch.ts#L35-L88](../../../packages/payload/src/uploads/safeFetch.ts#L35-L88): resolved-IP check in the agent, `redirect: 'manual'` | Any *new* server-side fetch of user URLs routes through safeFetch |
| **Uploads** | Safe filenames ([getSafeFilename.ts](../../../packages/payload/src/uploads/getSafeFilename.ts)), mime allowlists ([mimeTypeValidator.ts#L5-L18](../../../packages/payload/src/uploads/mimeTypeValidator.ts#L5-L18)), SVG detection ([detectSvgFromXml.ts](../../../packages/payload/src/uploads/detectSvgFromXml.ts)), file access re-checks doc access ([checkFileAccess.ts](../../../packages/payload/src/uploads/checkFileAccess.ts)) | SVG upload + inline serving = stored-XSS vector; restrict or sanitize; verify `Content-Disposition`/CSP for user files |
| **XSS** | React escaping by default in admin UI; rich text is *structured JSON* (Lexical), not HTML strings | Custom components using `dangerouslySetInnerHTML`; HTML converters on the render side ([richtext-lexical](../../../packages/richtext-lexical)) |
| **Injection** | No string-built SQL: drizzle parameterization; `Where` AST validated against known field paths ([validateQueryPaths](../../../packages/payload/src/database/queryValidation/validateQueryPaths.ts)) | Raw `payload.db.drizzle.execute(sql...)` in app code; Mongo operator injection via unvalidated JSON (`$where`) — query validation is the guard, keep input inside `Where` |
| **Secrets** | `PAYLOAD_SECRET` server-only; sanitizeInternalFields strips internals ([sanitizeInternalFields.ts](../../../packages/payload/src/utilities/sanitizeInternalFields.ts)) | Secrets in client bundles (exports-map discipline); `.env` files in templates |
| **Open redirects** | Admin redirects built via `formatAdminURL` | Custom `redirect(searchParams.next)` patterns in app code |
| **Rate limiting** | *Not built into core beyond login lockout* — deploy-level concern (proxy/platform) | Public endpoints (forgot-password, login) fronted by platform rate limits |
| **Dependency risk** | Lockfile, renovate-style updates, pnpm audit in CI (**inferred** — check [.github/workflows](../../../.github/workflows)) | New deps in PRs: maintenance status, install scripts |
| **Jobs endpoint** | default `defaultAccess` = any logged-in user ([defaults.ts#L57-L61](../../../packages/payload/src/config/defaults.ts#L57-L61)); local fallback `?? true` at [run.ts#L24](../../../packages/payload/src/queues/endpoints/run.ts#L24) | Production: explicit `jobs.access.run` checking a cron secret; never rely on the fallback |

## What a junior misses vs what a senior checks

- Junior: "the admin UI hides the delete button, so users can't delete." Senior: UI permissions are *rendered* access results ([getAccessResults.ts](../../../packages/payload/src/auth/getAccessResults.ts)); the API is the boundary — test it directly.
- Junior: validates the URL string. Senior: validates the resolved IP at connect time and blocks redirects.
- Junior: adds auth to the route. Senior: asks what *other* routes reach the same operation and whether the check lives at the choke point.

## Pre-merge security checklist

- [ ] No new `overrideAccess: true` reachable from user input; server functions re-authenticate (cf. [buildFormState.ts#L67](../../../packages/ui/src/utilities/buildFormState.ts#L67)).
- [ ] New collections/fields ship explicit access; hidden/sensitive fields marked.
- [ ] User-supplied URLs → safeFetch; user-supplied filenames → getSafeFilename; mime allowlist for new upload surfaces.
- [ ] No raw SQL/Mongo built from strings; queries stay inside `Where`.
- [ ] Errors don't leak internals (typed errors only); enumeration-safe auth messages preserved.
- [ ] Cookies: HttpOnly, correct SameSite/Secure combo; CSRF allowlist unchanged or intentionally edited.
- [ ] New background/cron endpoints have explicit non-default access.
- [ ] Tests exist for the *denial* path, not just the happy path.

**Drill**: run the checklist against Kata 1 and Kata 7 in [review katas](../04-code-reading-gym/04-review-katas.md); then against one real recent PR from the repo's git history (pick any `feat(ui)` PR). → interview: [08-interview-prep/03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q4, [05-.../05-debugging-and-code-review-rounds.md](../08-interview-prep/05-debugging-and-code-review-rounds.md) review round B.
