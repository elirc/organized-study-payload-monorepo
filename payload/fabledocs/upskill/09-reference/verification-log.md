# Verification Log

Authored: 2026-07-11, single docs-only pass. Repo state: working tree of `payload-monorepo` v4.0.0-beta.0 ([package.json](../../../package.json)); git history not available in this clone (no commits found via `git log`). **No build, dev-server, or test commands were executed.** All line anchors were confirmed by reading the files immediately before writing.

## Files read in full or in cited ranges (line anchors verified)

| File | Ranges verified |
| --- | --- |
| packages/payload/src/auth/executeAccess.ts | whole file (L1-L43) |
| packages/payload/src/collections/operations/create.ts | L1-L399 |
| packages/payload/src/collections/operations/find.ts | L1-L221 |
| packages/payload/src/auth/operations/login.ts | L1-L260 |
| packages/payload/src/auth/strategies/jwt.ts | whole file (L1-L133) |
| packages/payload/src/auth/cookies.ts | L1-L120 |
| packages/payload/src/auth/defaultAccess.ts | whole file |
| packages/payload/src/uploads/safeFetch.ts | whole file (L1-L111) |
| packages/payload/src/uploads/mimeTypeValidator.ts | whole file |
| packages/payload/src/utilities/initTransaction.ts | whole file (L1-L35) |
| packages/payload/src/utilities/handleEndpoints.ts | L63-L182 |
| packages/payload/src/database/combineQueries.ts | whole file |
| packages/payload/src/collections/dataloader.ts | L1-L140 |
| packages/payload/src/versions/saveVersion.ts | L60-L162 (+ grep of L15-L42) |
| packages/payload/src/queues/endpoints/run.ts | whole file (L1-L115) |
| packages/payload/src/config/sanitize.ts | L350-L428 (+ grep) |
| packages/payload/src/config/defaults.ts | greps confirming L57-L61, L135-L143 jobs access defaults |
| packages/drizzle/src/transactions/beginTransaction.ts | whole file (L1-L71) |
| packages/ui/src/utilities/buildFormState.ts | L60-L219 |
| packages/next/src/routes/rest/index.ts | whole file (L1-L61) |
| test/access-control/int.spec.ts | L1-L50 |
| CLAUDE.md, package.json (root) | read for commands/conventions |
| packages/ui/src/forms/Form/index.tsx | grepped landmarks only (L248, L372-377, L893) — surrounding behavior **not** fully read |
| packages/payload/src/queues/operations/runJobs/runJob/index.ts | grepped L30, L65, L87 status strings only |

## Directory listings inspected

Repo root; packages/; packages/payload/src (+auth, collections, collections/operations, queues, uploads, config); packages/drizzle/src; packages/next/src (+routes); packages/ui/src/utilities, forms/Form; test/ (partial).

## Commands run

Read-only only: `ls`, `git log --oneline` (returned nothing — no commits), `grep`/ripgrep searches, file reads. **Zero** install/build/test/dev commands → every workflow command in the suite is marked *inferred*.

## Key uncertainties (carried into the docs as labels)

1. **R1 runtime impact** ([handleEndpoints.ts#L102-L107](../../../packages/payload/src/utilities/handleEndpoints.ts#L96-L108)) — code reads wrong; behavior not executed.
2. **Job claiming semantics** — [runJobs/index.ts](../../../packages/payload/src/queues/operations/runJobs/index.ts) not read in full; concurrency behavior unknown (flagged *investigate* everywhere it appears).
3. **CSRF enforcement point** — config option seen in types; the checking code not located/read (flagged in [03-validation-auth](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)).
4. **External-fetch timeout/size limits** — [getExternalFile.ts](../../../packages/payload/src/uploads/getExternalFile.ts) not read.
5. **Upload rollback file cleanup coverage** — helper exists; kill-path coverage unverified.
6. **pbkdf2 details in auth/crypto.ts** — file listed, not read; password-hashing claims kept general.
7. **Health-check endpoint existence** — not found, may exist; marked inferred-absent.
8. **findByID access-constraint merging** — asserted from architecture knowledge; left as a learner verification task in [trace table 3](../04-code-reading-gym/02-trace-tables.md).

## Areas not covered by this curriculum

richtext-lexical internals; GraphQL package internals (only its delegation role); live-preview; plugin packages beyond naming; create-payload-app; templates/ and examples/; the `docs2`/`docs3` directories at root (purpose unknown, untouched); Sentry configuration details; the `tools/` releaser.

## Maintenance note

Anchors drift. When a link's line range looks wrong, search the file for the quoted identifier (e.g. `shouldUpdate`, `Blocked unsafe attempt`) — the concepts are stable even when lines move. Update anchors opportunistically as you study; that's itself a good drill.
