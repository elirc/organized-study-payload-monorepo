# Side Effects, Async & Reliability

## Map of side effects

| Side effect | Trigger | File | Runs inside tx? |
| --- | --- | --- | --- |
| Verification/reset emails | auth create / forgot-password | [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362), [auth/operations/forgotPassword.ts](../../../packages/payload/src/auth/operations/forgotPassword.ts) | **Yes** — sent before commit |
| Local file writes | upload create/update | [create.ts#L278-L280](../../../packages/payload/src/collections/operations/create.ts#L278-L280), cleanup [unlinkTempFiles.ts](../../../packages/payload/src/uploads/unlinkTempFiles.ts) | Disk isn't transactional — orphan risk on rollback |
| Cloud storage writes | storage-* adapters via hooks | [packages/plugin-cloud-storage](../../../packages/plugin-cloud-storage) | Same class of risk |
| External URL fetch | paste-URL upload | [getExternalFile.ts](../../../packages/payload/src/uploads/getExternalFile.ts) via [safeFetch.ts](../../../packages/payload/src/uploads/safeFetch.ts) | Network call in request path |
| User hooks (arbitrary!) | every operation | e.g. [create.ts#L215-L227](../../../packages/payload/src/collections/operations/create.ts#L215-L227) | Whatever the hook does |
| Job execution | run endpoint / autorun | [queues/endpoints/run.ts](../../../packages/payload/src/queues/endpoints/run.ts), [runJobs](../../../packages/payload/src/queues/operations/runJobs/index.ts) | Each task manages its own writes |
| Search/SEO/webhook-ish plugins | afterChange hooks | [packages/plugin-search](../../../packages/plugin-search) etc. | Inside the request, post-write |

## The concepts, defined on this repo

**Idempotency** — safe to run twice. Job handlers *must* be idempotent because failure accounting allows re-runs until `'error-reached-max-retries'` ([runJob/index.ts#L30, L65](../../../packages/payload/src/queues/operations/runJobs/runJob/index.ts#L30)). At-least-once is the queue's delivery model; dedupe belongs in the task (e.g. "send email if not already logged as sent").

**Retries & backoff** — per-task `retries` config with backoff options (see [queues/config/types](../../../packages/payload/src/queues/config/types) and the `waitUntil` handling in runJob). Distinguish *transient* (network) from *permanent* (validation) failures; retrying permanent failures just burns budget.

**Outbox pattern (what's absent, and why that matters)** — the email at [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362) is sent while the DB transaction is still open:
- Commit later fails → user got an email for an account that doesn't exist (*possible risk*, low frequency, catalogued in [risk register](../09-reference/risk-register.md)).
- Email hangs → transaction (and its locks/connection) held open for the duration.
The textbook fix is an **outbox**: write "email pending" as a row *in the same transaction*, send after commit (or from a job), mark sent. Payload has all the parts (jobs collection + transactions) but does not wire emails through it — a deliberate simplicity/consistency tradeoff you should be able to argue both ways in an interview.

**Backpressure & timeouts** — the run endpoint processes up to `limit` jobs per invocation and reports `remainingJobsFromQueried` ([run.ts#L71-L106](../../../packages/payload/src/queues/endpoints/run.ts#L71-L106)) so callers can loop without unbounded work per request — serverless-friendly chunking. For fetches, `safeFetch` disables redirects but check timeout handling (*investigate*: what bounds a slow-but-safe external file download?).

**Failure visibility** — job failures update the job doc (visible in admin) and log via `payload.logger.error({ err, msg })` ([run.ts#L82-L96](../../../packages/payload/src/queues/endpoints/run.ts#L82-L96)). Hooks that throw abort the operation and roll back the transaction — loud. Hooks that swallow errors are silent; review for `catch {}` in user-land hook examples.

**Scheduling** — cron-like schedules enqueue jobs when due, evaluated during run/handleSchedules ([queues/operations/handleSchedules](../../../packages/payload/src/queues/operations/handleSchedules), toggled at [sanitize.ts#L370-L389](../../../packages/payload/src/config/sanitize.ts#L370-L389) which also adds a stats global). Schedule evaluation depends on *something calling the endpoint* — on serverless, an external cron is part of your reliability story whether you like it or not.

## Risky-place checklist (use in review)

- [ ] Network calls inside an open transaction (email, storage, fetch) — can they move post-commit?
- [ ] Hook doing `payload.update()` *without* `req` — escapes the transaction (phantom writes on rollback).
- [ ] Hook doing heavy work synchronously — belongs in a queued task (`payload.jobs.queue`).
- [ ] Task handler not idempotent — re-run duplicates the effect.
- [ ] Anything relying on "the job will run soon" — nothing runs without a trigger on serverless.

## Drill

Design the outbox version of verification email for this codebase: which table, written where in [create.ts](../../../packages/payload/src/collections/operations/create.ts), consumed by which mechanism, idempotency key? Sketch it as a 10-line plan.

Self-grade — Basic: "send it after commit". Solid: pending-row-in-same-tx + job consumer + status transitions. Strong: idempotency key (`userID+tokenHash`), retry policy split by error class, and what the admin sees when sending fails (visibility). Bonus: you note `disableVerificationEmail` and resend flows must still work.

## Interview angle

- "How do you send an email exactly once when a user signs up?" → at-least-once + idempotency + outbox; contrast with this repo's simpler choice. → [08-interview-prep/03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q11–Q12, [04-system-design](../08-interview-prep/04-system-design-from-this-repo.md) variation 3.
- "What's idempotency and where did you need it?" → job re-runs, with the status enum anchor.
