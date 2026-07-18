# API & Data Modeling — 14 Question Cards

## Q1: "Authentication vs authorization — walk me through both in a system you know."
Anchor: strategies → `req.user` ([executeAuthStrategies](../../../packages/payload/src/auth/executeAuthStrategies.ts), [jwt.ts#L77-L133](../../../packages/payload/src/auth/strategies/jwt.ts#L77-L133)); access functions per operation ([executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42)).
Junior: defines the words.
Mid: pipeline separation — identity resolved once at the boundary; permissions evaluated per operation with the resolved user; cites the `boolean | Where` contract.
Senior: the default-policy question — Payload's "no access function = any authenticated user" (L34-36) and why defaults are policy; revocation via session ids.

## Q2: "How would you implement row-level security without DB-native RLS?"
Anchor: [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22) + [find.ts#L154](../../../packages/payload/src/collections/operations/find.ts#L154).
Junior: filter results after fetching.
Mid: constraint-injection — access returns a query fragment AND-ed into every read; pagination/counts stay correct.
Senior: compares with DB RLS (stronger guarantee, survives raw queries; less portable) and names the bypass surface (`overrideAccess`) as the thing to audit.

## Q3: "Design login lockout. What's tricky?"
Anchor: [login.ts#L221-L243](../../../packages/payload/src/auth/operations/login.ts#L221-L243) + comment L52-56.
Junior: counter + threshold.
Mid: concurrency — parallel failures race the counter; Payload re-checks after increment; enumeration-safe identical errors.
Senior: ownership contracts in code comments (who locks vs who checks); why increments happen *outside* the transaction (must persist on failure); tradeoff vs rate limiting at the edge.

## Q4: "How do you prevent IDOR?"
Anchor: ownership as `Where` constraints; the audit target is [CLAUDE.md](../../../CLAUDE.md)'s `overrideAccess` rule.
Junior: "check the user id on each route."
Mid: centralize scoping at the query layer so routes can't forget; per-route checks don't scale.
Senior: the *systemic* view — enumerate every path that can opt out of the choke point (Local API, server functions) and put review/lint pressure exactly there ([Ticket M12](../06-contribution-practice/02-mid-level-feature-tickets.md)).

## Q5: "Design a document schema with drafts and version history."
Anchor: [saveVersion.ts#L64-L151](../../../packages/payload/src/versions/saveVersion.ts#L64-L151); draft reads [find.ts#L176-L201](../../../packages/payload/src/collections/operations/find.ts#L176-L201).
Junior: `status` column on the row.
Mid: main table = published truth; versions table = snapshot log with `parent` FK; `_status`; autosave updates-in-place to bound write amplification.
Senior: invariants (parent/latest-version agreement, same transaction), retention (`max`), restore semantics, and snapshots-vs-diffs reasoning.

## Q6: "SQL or NoSQL for a CMS? Defend both."
Anchor: the adapter contract serving both ([database/types.ts](../../../packages/payload/src/database/types.ts)); array fields = child tables on SQL ([drizzle schema](../../../packages/drizzle/src/schema)) vs embedded arrays on Mongo.
Mid: document shape maps naturally to Mongo; SQL buys constraints/joins/reporting; shows the *same* logical model maps to both.
Senior: operational lens — transactions need replica sets on Mongo; nested-array writes are cheap on Mongo, join-heavy on SQL; pick per team ops maturity + query patterns, and name what you give up.

## Q7: "How do you paginate correctly?"
Anchor: [find.ts#L148-L162](../../../packages/payload/src/collections/operations/find.ts#L148-L162) (default limit, combined where), fabricated empty page L128-141.
Junior: offset/limit.
Mid: security filters must be *inside* the paginated query (post-filtering corrupts pages/counts); stable response envelope even for deny.
Senior: offset vs cursor at depth (offset scans); when `totalDocs` itself is the expensive part; unbounded `limit: 0` as an abuse surface ([Ticket M7](../06-contribution-practice/02-mid-level-feature-tickets.md)).

## Q8: "Where do transactions start and end in a well-factored service?"
Anchor: [initTransaction.ts](../../../packages/payload/src/utilities/initTransaction.ts) / commit / kill in operations; login's late start ([login.ts#L249-L250](../../../packages/payload/src/auth/operations/login.ts#L249-L250)).
Junior: "wrap each DB call."
Mid: transaction = the use case, opened at operation start, committed once by the owner; context carries it.
Senior: exceptions prove design — login starts its tx *after* password verification because attempt-counting must survive failed logins; side effects inside the window are the recurring hazard.

## Q9: "Design an API that supports both REST and GraphQL without duplicating logic."
Anchor: [pattern 5](../03-architecture-and-patterns/05-pattern-catalog.md); GraphQL package delegating to operations.
Mid: thin transports → shared operation layer; authz below transport.
Senior: where the abstraction strains — protocol-specific capabilities (joins off for GraphQL, [find.ts#L189](../../../packages/payload/src/collections/operations/find.ts#L187-L189)) and how to keep those leaks explicit.

## Q10: "How do you safely evolve a production schema?"
Anchor: expand/contract in [02-data-model](../03-architecture-and-patterns/02-data-model-and-persistence.md); migration ledger; Kata 6.
Junior: "run a migration."
Mid: additive → backfill → tighten; reversibility per phase.
Senior: this repo's twist — config *is* schema, so config deploys are schema deploys; version-snapshot tables retain old shapes (restore paths must tolerate); verification queries before contract.

## Q11: "Design reliable webhook/email delivery."
Anchor: what exists ([create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362) email-in-tx) vs the outbox design ([04-side-effects](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md), [Project 1](../06-contribution-practice/03-senior-build-projects.md)).
Junior: "call the webhook after saving."
Mid: at-least-once + idempotency keys + retries with backoff; failure visibility.
Senior: outbox in the same transaction; poison-message handling; and the honest cost argument for *not* building it when volume is low.

## Q12: "How does a database-backed job queue work? When does it stop working?"
Anchor: [pattern 11](../03-architecture-and-patterns/05-pattern-catalog.md); [run.ts](../../../packages/payload/src/queues/endpoints/run.ts); claiming semantics (*investigate* status honestly — saying "I'd verify claiming before betting on it" is a senior answer).
Mid: jobs table + poller + status transitions; HTTP-triggered for serverless.
Senior: SKIP LOCKED claiming, stalled-job reaping, queue-depth observability; graduation criteria to dedicated brokers.

## Q13: "Find and fix an N+1 in an API you didn't write."
Anchor: [dataloader.ts#L49-L133](../../../packages/payload/src/collections/dataloader.ts#L49-L133); measurement approach in [04-performance-thinking](../05-quality-engineering/04-performance-thinking.md).
Junior: "add an include/join."
Mid: measure query counts first; batch by args; cite privilege-aware batch keys.
Senior: structural prevention (loader at the population layer, lint/review pressure on per-doc queries in hooks) over spot fixes.

## Q14: "Cache a read-heavy endpoint. What breaks first?"
Anchor: [Project 6](../06-contribution-practice/03-senior-build-projects.md) design; kv packages ([packages/kv-redis](../../../packages/kv-redis)); the dataloader's key discipline as the cautionary pattern.
Junior: "put Redis in front."
Mid: invalidation on write paths; key includes locale/select variants.
Senior: privilege-aware keys (never share cached results across access contexts), transaction interplay (bypass cache mid-tx), stampede protection — three failure modes named before the interviewer asks.
