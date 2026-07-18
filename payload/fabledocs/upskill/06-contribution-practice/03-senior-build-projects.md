# Senior Build Projects

Six projects, 2 days–4 weeks. Each is realistic — the kind of thing this project's maintainers might actually accept (several align with existing package patterns). Deliver each with: problem statement, design checklist, migration plan, test plan, security plan, performance plan, rollout/rollback, open questions.

---

## Project 1: Transactional outbox for emails and webhooks (1-2 weeks)

Problem: side effects fire inside open transactions ([create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362)); rollbacks can't unsend, failures are invisible. Product value: reliability story for every Payload app.
Architecture decisions: outbox as injected collection (pattern: [sanitize.ts#L391-L405](../../../packages/payload/src/config/sanitize.ts#L391-L405)); write effect-row in-tx; consume via the existing jobs runner; idempotency key column; effect handlers registered like tasks.
Likely files: new `packages/payload/src/effects/` (or plugin first), touch points in operations where email sends today, [queues](../../../packages/payload/src/queues) integration.
Migration plan: plugin-first (zero core risk) → RFC → core adoption behind config flag. Test plan: rollback-no-send, crash-between-commit-and-flush (at-least-once + dedupe), retry exhaustion visibility. Security: outbox rows may contain PII — access-restrict, redact payloads option. Performance: one extra insert per effectful write; batch flush.
Rollout/rollback: flag; consumers idempotent so replay-safe. Open questions: ordering guarantees? per-effect queues?
Stretch: webhook signatures + delivery dashboard.
Interview story potential: the definitive "designed for reliability" system-design story.

## Project 2: OpenTelemetry instrumentation package (`@payloadcms/otel`-style) (1-2 weeks)

Problem: no built-in tracing/metrics ([observability gaps](../05-quality-engineering/06-observability-and-operations.md)).
Architecture: wrap operations via `beforeOperation`/`afterOperation` hooks + a db-adapter proxy for query spans; exemplar package structure from [packages/plugin-sentry](../../../packages/plugin-sentry).
Test plan: span-tree assertions with the OTel in-memory exporter; overhead benchmark (field-perf style). Security: no doc data in span attributes by default. Performance: sampling config; zero-cost when disabled.
Rollout: plugin, semver-independent. Open questions: form-state server functions — traceable without patching `ui`?
Interview story: "added observability to a framework without touching its core."

## Project 3: Real contribution campaign — 3 merged PRs (2-4 weeks, elapsed)

Problem: everything else here is practice; this is the real thing.
Plan: Ticket 1 (method-override fix) + Ticket 18's triage output + one `good first issue` from the tracker. Follow [ISSUE_GUIDE.md](../../../ISSUE_GUIDE.md) and [CONTRIBUTING.md](../../../CONTRIBUTING.md); conventional-commit titles; test with every PR.
Success = merged, or substantive maintainer engagement with a well-argued close.
Interview story: "merged PRs into Payload" — verifiable, and the process (issue → repro → fix → review cycles) is the STAR body.

## Project 4: Multi-tenant SaaS starter on plugin-multi-tenant (1-2 weeks)

Problem: prove you can *apply* the framework's authz model end-to-end.
Architecture: use [packages/plugin-multi-tenant](../../../packages/plugin-multi-tenant); tenant-scoped collections, roles (owner/member/viewer), invitations; every access function returns `Where` constraints ([pattern 1](../03-architecture-and-patterns/05-pattern-catalog.md)); cross-tenant test battery (recipe 4 style) as the centerpiece.
Test plan: the isolation matrix — every collection × every role × every operation. Security: this *is* the security plan. Performance: index every tenant-scoping field.
Open questions: shared-schema vs schema-per-tenant tradeoffs — write the ADR.
Interview story: "built and *proved* tenant isolation" — the most asked mid-level design topic.

## Project 5: Load-test rig + performance report for the REST API (1 week)

Problem: perf claims in this curriculum are anchored but unmeasured ([04-performance-thinking.md](../05-quality-engineering/04-performance-thinking.md)).
Plan: k6/autocannon rig against `pnpm run dev:postgres` with seeded data (10k docs, arrays, relationships); measure list/read/create at depths 0-2; statement counts via Postgres logs; publish a report with flame charts.
Decisions: what's the SLO frame? p95 per operation class.
Test plan: the rig is the test. Rollout: report + any found wins become tickets (e.g. missing index on access-constraint fields).
Interview story: "measured a framework's perf envelope and turned findings into upstream tickets."

## Project 6: Contract-first adapter: KV-store-backed read replica cache (2-4 weeks, ambitious)

Problem: repeated reads (form state, populated relationships) hit the DB every time; the repo already ships a KV abstraction ([packages/kv-redis](../../../packages/kv-redis), [packages/payload/src/kv](../../../packages/payload/src/kv)).
Architecture: read-through cache layer for `findByID` keyed by `(collection, id, locale, select)` with **invalidation on afterChange/afterDelete in the same request** — the hard part; write an invalidation-correctness test battery (create→read→update→read).
Migration: opt-in per collection. Security: cache keys must include access context or only cache `overrideAccess` internal reads — decide and defend (see the dataloader's batch-key lesson, [pattern 8](../03-architecture-and-patterns/05-pattern-catalog.md)).
Performance: hit-rate metric; stampede protection.
Open questions: transactions vs cache (dirty reads mid-tx) — likely bypass cache when `req.transactionID` present.
Interview story: caching + invalidation + privilege-aware keys = three interview topics in one artifact.

---

**Choosing**: interviews in <4 weeks → Projects 3+4. Building senior judgment → 1 or 6. Ops-curious → 2 or 5.
