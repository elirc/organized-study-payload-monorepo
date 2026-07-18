# Observability & Operations

## What exists in this repo

| Concern | Implementation | Anchor |
| --- | --- | --- |
| Logging | pino via `payload.logger`; strict call convention (`{ err, msg }`, never `(msg, err)`) | [CLAUDE.md](../../../CLAUDE.md) logger rules; usage e.g. [run.ts#L83-L87](../../../packages/payload/src/queues/endpoints/run.ts#L83-L87), [beginTransaction.ts#L66](../../../packages/drizzle/src/transactions/beginTransaction.ts#L66) |
| Error tracking | Sentry wired in the dev app ([sentry.server.config.ts](../../../sentry.server.config.ts), [instrumentation.ts](../../../instrumentation.ts)); plugin for user apps ([packages/plugin-sentry](../../../packages/plugin-sentry)) | — |
| Error boundaries (UI) | root [app/global-error.tsx](../../../app/global-error.tsx); typed API errors → consistent JSON ([routeError.ts](../../../packages/payload/src/utilities/routeError.ts)) | — |
| Job visibility | jobs are documents — status, errors, attempts inspectable in admin; run endpoint returns `remainingJobsFromQueried` ([run.ts#L99-L106](../../../packages/payload/src/queues/endpoints/run.ts#L99-L106)) | — |
| Migration ledger | `payload-migrations` collection records applied migrations | [packages/payload/src/database/migrations](../../../packages/payload/src/database/migrations) |
| Metrics / tracing | **Not built into core** — bring OpenTelemetry/platform APM yourself | — |
| Health checks | No dedicated core endpoint found (*inferred*; verify) — platform-level or a trivial custom endpoint | — |

## "How would I know this broke?" — per major flow

| Flow | Broke-signal today | Gap you'd close as owner |
| --- | --- | --- |
| REST create (Flow 1) | 4xx/5xx rates at the platform; Sentry exceptions | Per-collection error-rate dashboards; slow-tx alerts (pool wait) |
| Login (Flow 2) | User complaints; Sentry only if thrown *outside* the auth catch | Login failure-rate metric split by cause — the broad catch at [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132) hides infra failures (Scenario 4 in [debugging](03-systematic-debugging.md)) |
| Access filtering (Flow 3) | *Silence* — wrong filtering isn't an error, it's wrong data | Canary tests in CI/staging: fixture users asserting visibility sets (cheap, high value) |
| Versions (Flow 4) | Version-count anomalies visible only manually | Invariant check (parent updatedAt vs latest version) as a scheduled job |
| Jobs (Flow 5) | Job docs with error status; run endpoint 500s ([run.ts#L89-L96](../../../packages/payload/src/queues/endpoints/run.ts#L89-L96)) | Queue-depth + oldest-runnable-age metric; alert when age > cadence |
| Uploads (Flow 6) | Exceptions; safeFetch throws "Blocked unsafe attempt" ([safeFetch.ts#L48](../../../packages/payload/src/uploads/safeFetch.ts#L48)) | Log+count blocked SSRF attempts (security signal, not just an error) |
| Admin form state (Flow 7) | Sentry client errors; users report slowness | Server-function duration histogram by collection |

## Deploy & rollback thinking

- **Schema**: config change = schema change. Deploys with migrations need order thinking: expand/contract ([02-data-model](../03-architecture-and-patterns/02-data-model-and-persistence.md)); `migrate:down`/`migrate:status` exist per adapter ([packages/drizzle/src](../../../packages/drizzle/src)).
- **Secret rotation**: rotating `PAYLOAD_SECRET` = mass logout (JWTs invalid). Schedule it; don't let it *happen* to you via per-deploy env generation.
- **Jobs during deploys**: in-flight jobs on a dying pod → rely on retries/idempotency; drain by letting `remainingJobsFromQueried` hit zero before cutover if you can.
- **Rollback**: code rollbacks are easy; *data written by the new version* isn't rolled back with it. Versioned docs help (old snapshots exist); schema contract-phase changes are the dangerous ones.

## Drill

For one flow you own (pick Flow 5), write the three alerts you'd page on, with thresholds and *why those numbers*. Self-grade — Basic: error-rate alert. Solid: queue-age alert with cadence-derived threshold. Strong: a *silence* detector (no successful run in N × cadence) — the class of alert juniors never write.

## Interview angle

"How do you operate this in production?" is the closer question in most system-design rounds. The strong shape: logging conventions → error tracking → the one *silent* failure mode you'd instrument (access filtering) → deploy/rollback with migration phases. → [08-interview-prep/04-system-design-from-this-repo.md](../08-interview-prep/04-system-design-from-this-repo.md), step 6.
