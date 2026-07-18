# Refactor & Design Katas (Senior)

Eight katas. Do them as *written artifacts* (design note, RFC, or annotated diff) — the writing is the skill. Self-grading criteria under each.

## Kata 1: Boundary leak audit — `req.payloadAPI` in operations
Task: find every transport-conditional inside operations (e.g. GraphQL joins disabled at [find.ts#L189, L213](../../../packages/payload/src/collections/operations/find.ts#L187-L213)). Classify each: necessary capability difference vs leak. Propose the abstraction that removes one (e.g. a `capabilities` object on `req` instead of a protocol name).
Grade — Solid: complete inventory with classifications. Strong: your abstraction handles a *future* transport (MCP server — [packages/plugin-mcp](../../../packages/plugin-mcp) exists!) without edits to operations.

## Kata 2: Outbox RFC
Task: write the full RFC for [Project 1](03-senior-build-projects.md) using the repo-tailored template in [07-.../02-writing-prs-and-rfcs.md](../07-career-and-collaboration/02-writing-prs-and-rfcs.md). One page max.
Grade — Solid: correct delivery-semantics vocabulary; migration path. Strong: a "why not" section that steelmans the status quo (see the [critique drill](../03-architecture-and-patterns/06-architecture-critique.md)) and quantifies when the added complexity pays.

## Kata 3: Split a module — `login.ts`
Task: [login.ts](../../../packages/payload/src/auth/operations/login.ts) mixes credential resolution (L110-L204), attempt/lockout policy (L224-L243), and session/token issuance (L249+). Design the three-function split with explicit contracts; note which tests pin current behavior.
Grade — Solid: clean seams, no behavior change. Strong: you notice the lockout ownership comment (L52-56) and make that contract *typed* rather than commented; you list which seams are public (breaking) vs internal (free).

## Kata 4: Remove duplication — the two run endpoints
Task: [run.ts](../../../packages/payload/src/queues/endpoints/run.ts) and [handleSchedules.ts](../../../packages/payload/src/queues/endpoints/handleSchedules.ts) share access-check + param-parsing shape. Extract without over-abstracting.
Grade — Solid: shared helper for access + parsing; both endpoints shrink. Strong: your extraction makes the fail-open fallback (`?? (() => true)`) exist in exactly one place — and you change it to fail closed, with the argument written up.

## Kata 5: Improve type safety — kill twelve `!`s
Task: in [create.ts](../../../packages/payload/src/collections/operations/create.ts), replace non-null assertions on sanitized-config-guaranteed values with types that carry the guarantee (a `SanitizedOperationArgs` type or `MarkRequired`, cf. [initTransaction.ts#L10](../../../packages/payload/src/utilities/initTransaction.ts#L10)).
Grade — Solid: compiles, no runtime change, fewer assertions. Strong: you document why the remaining `!`s must stay (genuinely dynamic) and the PR is reviewable in one sitting (limit scope!).

## Kata 6: Design a migration — rename a field in production
Task: a deployed app renames `posts.subtitle` → `posts.tagline` (Postgres, versions enabled, 2M rows). Write the full plan: expand/contract phases, version-table implications ([saveVersion.ts](../../../packages/payload/src/versions/saveVersion.ts) writes snapshots with old keys!), backfill batching, rollback at each phase.
Grade — Solid: correct phases with the config-compiles-to-schema twist. Strong: you handle the versions tables (old snapshots keep old keys — restore must map or tolerate), and you specify the *verification query* run before contract.

## Kata 7: Reduce N+1 — hooks that query per-doc
Task: given a (fake) afterRead hook that fetches the author's org per doc, design the fix inside Payload's primitives: share `req` (dataloader batching — [dataloader.ts#L113-L133](../../../packages/payload/src/collections/dataloader.ts#L113-L133)), or restructure as a `join`/depth population. Show query counts before/after.
Grade — Solid: correct use of `req` + measured counts. Strong: you articulate when the dataloader *can't* save you (different find args per doc → distinct batch keys) and redesign the data access instead.

## Kata 8: Review a flawed PR — the full kata
Task: take Kata 5 from the [review katas](../04-code-reading-gym/04-review-katas.md) (jobs status filter + copied fail-open default) and write the complete review: line comments, a summary comment with severity triage, and the follow-up issue for the systemic problem (default duplication).
Grade — Solid: all blocking findings, kind language. Strong: your summary separates "this PR" from "the system problem this PR revealed," files the latter as its own issue draft, and proposes the regression test that locks the fix.
