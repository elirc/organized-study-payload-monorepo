# Debugging & Code Review Rounds — Timed Simulations

Run these with a timer and, ideally, a friend playing interviewer (follow-up scripts included). Narrate *structure* first: interviewers grade the search, not the destination.

---

## Debugging round A (25 min): "Private documents leaking"

Setup: [Scenario 1](../05-quality-engineering/03-systematic-debugging.md) — user B sees user A's notes via a dashboard endpoint.
Your opening move (say it): "Two hypothesis branches: the access rule is wrong, or something bypasses it. I'll test the rule in isolation first because it's cheaper."
Interviewer follow-ups: *"The access function looks correct."* → pivot to call-site audit (grep for Local API calls; the `overrideAccess` default). *"Why does the framework default that way?"* → trusted-server-context reasoning + where it's documented ([CLAUDE.md](../../../CLAUDE.md)). *"How do you stop this recurring?"* → lint rule / review checklist ([Ticket M12](../06-contribution-practice/02-mid-level-feature-tickets.md)).
Rubric — Basic: finds the missing `overrideAccess: false`. Solid: structured branch-split narration; regression test proposed ([recipe 4](../05-quality-engineering/02-writing-tests-here.md)). Strong: systemic prevention + the `totalDocs` leak nuance.

## Debugging round B (25 min): "Everyone logged out after deploy"

Setup: [Scenario 4](../05-quality-engineering/03-systematic-debugging.md).
Opening move: "Token verification or user lookup? A failing verify and a failing DB read *look identical* here — [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132) collapses them."
Follow-ups: *"Secret is unchanged."* → DB connectivity window during deploy, swallowed by the catch. *"Fix?"* → distinguish failure classes before collapsing; log the class; alert on failure *rate*.
Rubric — Solid: reaches secret-rotation *and* the swallowed-error alternative. Strong: articulates "broad catches at auth boundaries turn incidents into mysteries" unprompted.

## Debugging round C (30 min): "Duplicate emails from jobs"

Setup: [Scenario 3](../05-quality-engineering/03-systematic-debugging.md). Includes the honesty test: you *don't know* the claiming semantics.
Strong move: "Before theorizing, I'd verify whether execution or enqueue duplicates — count job docs. Then I'd write a two-concurrent-runners test rather than reading my way to confidence."
Follow-ups: *"It's execution-side."* → claiming atomicity, SKIP LOCKED, idempotency keys in handlers. *"You can't change the queue."* → dedupe in the handler (sent-log with unique key).
Rubric — Strong: says "at-least-once" and "idempotency" within the first five minutes and proposes the experiment before the fix.

## Debugging round D (20 min): "Admin form loses a colleague's edits"

Setup: two editors, last save wins, one loses work.
Path: locked-documents system ([packages/payload/src/locked-documents](../../../packages/payload/src/locked-documents)) — is locking enabled/respected? Stale-data detection args in [buildFormState.ts#L93-L105](../../../packages/ui/src/utilities/buildFormState.ts#L93-L105). Draft/version interplay: was the "lost" edit actually a version row ([findVersions](../../../packages/payload/src/collections/operations/findVersions.ts))?
Rubric — Solid: distinguishes data-loss from visibility (check version rows first). Strong: maps the conflict-handling spectrum (LWW → stale-check → locks) and where this product sits.

---

## Review round A (20 min): the dashboard endpoint

Review [Kata 1](../04-code-reading-gym/04-review-katas.md) aloud as if pairing with the author. Rubric: finds the authz bypass (blocking) in <5 min, phrases it kindly, proposes the exact fix + test.

## Review round B (20 min): the cookie "simplification"

Review [Kata 6](../04-code-reading-gym/04-review-katas.md). Tests whether you know *platform* rules (SameSite=None requires Secure) and can defend seemingly-arbitrary code — [cookies.ts#L50](../../../packages/payload/src/auth/cookies.ts#L50) encodes a browser behavior. Strong: you suggest pinning it with a comment + test so the next simplifier is stopped by CI, not by luck.

## Review round C (30 min): the parallelization PR

Review [Kata 2](../04-code-reading-gym/04-review-katas.md) (Promise.all in the dataloader). The trap: it looks like an obvious win. Rubric — Basic: asks for benchmarks. Solid: finds the shared-transaction hazard via the code comment ([dataloader.ts#L91](../../../packages/payload/src/collections/dataloader.ts#L91-L93)). Strong: proposes the *conditional* parallelization (no shared transactionID → safe) with the test that proves it, converting a rejection into a collaboration.

---

**Meta-rubric for all rounds**: did you (1) state a hypothesis structure before diving, (2) choose the cheapest discriminating test, (3) name the fix *and* the prevention, (4) stay kind? That's the loop interviewers are scoring, in every round, every company.
