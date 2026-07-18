# Behavioral STAR Stories — 9 Worksheets

Fill each worksheet after doing the sourced work from [06-contribution-practice](../06-contribution-practice/README.md). A story you *did* beats a story you polished. Rehearsal check applies to all: **under 2 minutes? concrete numbers? ends with impact?**

---

## Story 1: "Walk me through a complex codebase you learned quickly"
Prompts: ramp-up speed, learning ability, "tell me about your current project".
Source: this curriculum itself.
S/T: 40+ package monorepo (CMS engine, 5 DB adapters, RSC admin panel); needed working knowledge fast.
A: mapped the system before reading details (system map → key flows); traced seven end-to-end flows with file anchors; verified understanding by writing tests and a small fix rather than just reading.
R: could locate any behavior in minutes; found a real bug by reading slowly ([handleEndpoints.ts#L106](../../../packages/payload/src/utilities/handleEndpoints.ts#L96-L108)).
Evidence: your trace tables, the bug ticket.
Senior-signal: "I read code in flows, not files, and I validate understanding by predicting behavior before running it."
Resume bullet: Mapped and documented a 40-package OSS monorepo's architecture; identified and reported a routing defect.

## Story 2: "Tell me about a bug you found that nobody else had"
Prompts: attention to detail, initiative. Source: Ticket 1 (method-override URL rebuild).
S/T: routing layer rebuilds URLs for method-override requests. A: read the rebuild slowly; spotted `fallbackLocale` receiving `data.depth` and a malformed `&` case; wrote failing tests for four param combinations; fixed with URLSearchParams. R: repro tests + fix (merged, or filed with repro).
Senior-signal: found by *reading*, proven by *tests*, scoped surgically.
Resume bullet: Diagnosed and fixed a query-param corruption bug in Payload CMS's HTTP routing layer.

## Story 3: "A time you disagreed with a technical decision"
Prompts: conflict, influence. Source: the email-in-transaction critique ([architecture-critique](../03-architecture-and-patterns/06-architecture-critique.md)) or a real review exchange from Project 3.
Structure the A carefully: you argued with evidence (failure scenario: commit fails after email sends), *steelmanned* the current design (simplicity, rarity, resendability), proposed the smallest change (post-commit hook), accepted the outcome.
Senior-signal: disagreement conducted through failure modes and tests, not preference; you can lose gracefully and document the tradeoff.
Resume bullet: only if it shipped.

## Story 4: "Tell me about a time you improved security"
Source: security-checklist audit (Kata 1/7 reviews, or a real `overrideAccess` audit of an app you build — Project 4).
S/T: server-side code paths could bypass access control by default. A: audited every Local API call site; added `overrideAccess: false` + user threading; wrote cross-tenant denial tests (recipe 4) including the `totalDocs` leak check. R: N call sites fixed, isolation matrix green.
Senior-signal: you audited the *class*, not the instance, and left tests guarding it.

## Story 5: "A time you had to work with unfamiliar/legacy code carefully"
Source: Kata 5 (removing non-null assertions) or Ticket 4 (error message) — any change inside `create.ts`.
Emphasize: characterization tests first; smallest possible diff; respected conventions you didn't choose.
Senior-signal: "I changed behavior-adjacent code without changing behavior, and proved it."

## Story 6: "Tell me about debugging something intermittent"
Source: run [debugging Scenario 3 or 4](../05-quality-engineering/03-systematic-debugging.md) as a real exercise (build the concurrent-runner test).
S/T: duplicated job execution under overlapping cron. A: split enqueue-vs-execute hypotheses with a doc count; built a two-runner concurrency test; measured. R: whatever you actually found — *both outcomes are good stories* ("proved it safe" vs "found the race").
Senior-signal: vocabulary (at-least-once, idempotency) + experiment-before-fix.

## Story 7: "A time you made a system more observable / operable"
Source: Ticket M4 (login observability) or the alerts drill in [observability](../05-quality-engineering/06-observability-and-operations.md).
Emphasize the *silent* failure class you instrumented (swallowed auth errors; access misfiltering canaries).
Senior-signal: "I alert on silence, not just errors."

## Story 8: "Tell me about contributing to open source / working with an external team"
Source: Project 3 (real PR campaign).
S/T: contribution to a high-traffic OSS repo with strict conventions. A: issue-first discussion, minimal repro as a test suite, conventional-commit discipline, responsive review cycles. R: merged PR(s) / maintainer engagement; what you learned about communicating across trust boundaries.
Resume bullet: Contributed merged fixes to Payload CMS (30k+ stars): <specifics>.

## Story 9: "A mistake you made and what changed after"
Source: honest material from doing this curriculum — e.g., your first ticket attempt bundled a refactor and had to be split; or a test you wrote that passed while the behavior was broken (the `overrideAccess` trap in [recipe 3](../05-quality-engineering/02-writing-tests-here.md)).
The R must be a *changed behavior*, not a feeling: "now I write the denial-path test first" / "now I keep PRs under N lines and file follow-ups."
Senior-signal: specific, recent, systematized. Interviewers distrust candidates whose last mistake was years ago.

---

**Mapping table** (rehearse the redirects): conflict → 3; failure → 9; ambiguity → 6; leadership/influence → 3 or 8; technical depth → 1 or 2; security → 4. Two stories cover most prompts if you know their pivots — but bring all nine.
