# System Design From This Repo

**The exercise**: *"Design a headless CMS: content types defined by developers, an admin panel for editors, an API for websites to consume, drafts and publishing, file uploads, background work."* You are reverse-engineering Payload — at every step: what a candidate should say, what this repo actually chose (with anchors), and what a simpler/stronger alternative looks like. Cross-reference: [03-architecture-and-patterns/06-architecture-critique.md](../03-architecture-and-patterns/06-architecture-critique.md).

## Step 1: Requirements (3 minutes, out loud)

Functional: define content types; CRUD via API + admin UI; auth for editors *and* API consumers; drafts/versions; uploads; localization (ask!); background jobs.
Non-functional: correctness of permissions > raw scale (CMS traffic is read-heavy, editor count is small); multi-database? multi-tenant? — **ask**, they change everything.
- Junior: jumps to tables. Mid: separates functional/non-functional. Senior: identifies the *shape* of load (read-heavy public API, write-light admin) and lets that drive everything after.

## Step 2: The core abstraction

Say: "Everything hangs off one artifact: a **config** describing content types. From it derive the DB schema, the API, validation, the admin UI, and the TypeScript types — one source of truth."
Repo reality: `CollectionConfig`/`Field` union ([collections/config/types.ts](../../../packages/payload/src/collections/config/types.ts)); config compiled at boot ([sanitize.ts#L350-L428](../../../packages/payload/src/config/sanitize.ts#L350-L428)); generated types ([payload-types.ts](../../../payload-types.ts)).
Alternative: DB-defined content types (Contentful-style, editable at runtime) — more flexible for non-devs, loses type generation and git-reviewable schema. Name the tradeoff.

## Step 3: API sketch

Say: "Three surfaces — REST for consumers, optional GraphQL, and an in-process API for server code — all delegating to one operation layer so authorization can't diverge."
Repo reality: catch-all REST route ([rest/index.ts#L8-L61](../../../packages/next/src/routes/rest/index.ts#L8-L61)) → [handleEndpoints](../../../packages/payload/src/utilities/handleEndpoints.ts#L63) → operations ([create.ts#L64](../../../packages/payload/src/collections/operations/create.ts#L64)); Local API defaults to trusted mode (the foot-gun to mention!).
Junior: routes per resource. Mid: the shared operation layer. Senior: names the trusted-caller bypass as a *designed risk* and where to audit it.

## Step 4: Data model

Say: whiteboard `posts`, `posts_versions` (parent FK, `_status`, autosave flag), `users` (+sessions), `media`, `jobs`, plus per-locale storage.
Repo reality: versions ([saveVersion.ts#L86-L111](../../../packages/payload/src/versions/saveVersion.ts#L86-L111)); arrays/blocks → child tables on SQL ([drizzle schema](../../../packages/drizzle/src/schema)); system collections injected ([sanitize.ts#L391-L428](../../../packages/payload/src/config/sanitize.ts#L391-L428)).
Alternatives: JSONB blobs (simpler writes, weaker constraints/queries) vs full relational decomposition (Payload's SQL choice). Snapshots vs diffs for versions — snapshots restore trivially, cost storage; cap with retention ([saveVersion.ts#L140-L151](../../../packages/payload/src/versions/saveVersion.ts#L140-L151)).

## Step 5: AuthZ (the differentiating 10 minutes)

Say: "Access = function per operation returning true/false/**or a query constraint**; constraints AND into every read, so row-level security is pagination-correct by construction."
Repo reality: [executeAccess.ts#L13-L42](../../../packages/payload/src/auth/executeAccess.ts#L13-L42), [combineQueries.ts#L8-L22](../../../packages/payload/src/database/combineQueries.ts#L8-L22). AuthN: JWT cookie + session-id revocation ([jwt.ts#L104-L114](../../../packages/payload/src/auth/strategies/jwt.ts#L104-L114)), lockout ([login.ts#L224-L243](../../../packages/payload/src/auth/operations/login.ts#L224-L243)).
This step is where mid-level candidates win or lose. Junior: role checks per route. Mid: the constraint-returning access function. Senior: default policy (no function = any logged-in user — defaults are policy!), field-level access, and the bypass audit.

## Step 6: Reliability, jobs, operations

Say: "Uploads need SSRF-safe URL fetching and doc-level file access; emails ideally go through an outbox; jobs are a DB-backed queue triggered over HTTP for serverless."
Repo reality: [safeFetch.ts#L35-L88](../../../packages/payload/src/uploads/safeFetch.ts#L35-L88); email currently in-transaction ([create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362) — say what you'd change and *why it's defensible as-is*); jobs ([run.ts#L11-L110](../../../packages/payload/src/queues/endpoints/run.ts#L11-L110)). Close with observability: the silent failure to instrument is wrong access filtering ([observability doc](../05-quality-engineering/06-observability-and-operations.md)).

## Variation prompts (practice each as a 10-minute delta)

1. **"Add multi-tenancy."** Tenant field on everything + access constraints scoped by tenant membership (exists: [packages/plugin-multi-tenant](../../../packages/plugin-multi-tenant)); discuss shared-schema vs DB-per-tenant; index tenant keys; the audit story for bypass paths.
2. **"Add real-time collaborative editing."** Start honest: current design is lock-based ([locked-documents](../../../packages/payload/src/locked-documents) + stale checks [buildFormState.ts#L93-L105](../../../packages/ui/src/utilities/buildFormState.ts#L93-L105)). Escalate: presence → field-level merge → CRDT/OT; cost each step; most CMS products stop at locks + presence.
3. **"10× the traffic."** Read-heavy: CDN + cache the public API (privilege-aware keys! [Q14](03-api-and-data-modeling-questions.md)); DB read replicas (staleness vs drafts); the write path is rarely the problem — say so.
4. **"Make content types editable at runtime by admins."** The hard one: config is compile-time here (types, schema, import map all generated). Discuss a meta-collection describing types, dynamic validation, and what you lose (type generation, git review, migration story). Knowing *why Payload didn't* is the senior answer.

## Self-grade rubric

Basic: coherent boxes + tables, CRUD works. Solid: one-choke-point operations layer, constraint-based authz, versions modeled with an invariant stated. Strong: defaults-are-policy observation, side-effect/transaction placement, one honest "here's what I'd verify before claiming" (job claiming semantics), and every choice priced with an alternative. Time-box a full run at 40 minutes, aloud, twice before any real interview.
