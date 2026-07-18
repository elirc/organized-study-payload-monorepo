# Learning Rubrics

Observable behaviors, not vibes. Grade yourself per row; "interview-ready" is the bar for confidently fielding that topic in a mid-level loop.

| Skill | Junior (observable) | Mid (observable) | Senior (observable) | Interview-ready when… |
| --- | --- | --- | --- | --- |
| Codebase navigation | Finds a named file with search | Locates *behavior* (e.g. "where do drafts get queried") in <5 min via flows | Predicts where code must live before looking; notices what's *absent* | You can narrate Flow 1 & 3 cold with file names |
| Authorization | Adds a role check when told | Writes constraint-returning access functions; tests denial paths incl. `totalDocs` | Audits bypass surfaces (`overrideAccess`) systematically; treats defaults as policy | You can answer [API Q1/Q2/Q4](../08-interview-prep/03-api-and-data-modeling-questions.md) at the "mid adds" level unprompted |
| Transactions & consistency | Knows what a transaction is | Passes `req` habitually; can explain ownership (`shouldCommit`) | Designs side-effect placement (outbox thinking); spots convention-held invariants | You can explain [initTransaction](../../../packages/payload/src/utilities/initTransaction.ts) including the Promise trick |
| Async & reliability | Awaits things correctly | Names at-least-once vs at-most-once; writes idempotent handlers | Designs claiming/reaping; proposes the experiment before the fix | Debugging round C at Solid |
| Data modeling | CRUD tables | Models versions/drafts with invariants; expand/contract migrations | Prices snapshots-vs-diffs, SQL-vs-Mongo per workload | System-design step 4 at Solid |
| React/RSC | Components render, state works | Explains server/client boundary + serialization limits; state placement deliberate | Designs around the boundary (import maps, server-authoritative state) | Frontend Q1/Q2/Q4 fluent |
| TypeScript | Annotates params | Uses unions/narrowing/generics; reads the repo's generic plumbing | Designs types that carry invariants; knows where to be loose | JS Q8-Q11 fluent |
| Testing | Writes happy-path tests | Tests denial/failure paths; self-cleaning suites; right layer per behavior | Characterization before refactor; designs conformance/perf suites | You wrote recipes 3, 4, 7 yourself |
| Debugging | Reproduces and pokes | Hypothesis-splits; cheapest discriminating probe first | Instruments silent failure classes; prevention follows fix | Rounds A & B at Solid |
| Performance | Reacts to slowness | Measures first; finds N+1s; knows the repo's hotspot map | Sets budgets; fixes categories not instances | Perf drill predictions within ±2 statements |
| Security | Escapes/validates input when reminded | Runs the [pre-merge checklist](../05-quality-engineering/05-security-checklist.md) unprompted; knows SSRF/IDOR mechanics | Threat-models new surfaces; socket-level thinking | You can teach safeFetch's three bypass defenses |
| Review & communication | Approves or nitpicks | Observation→consequence→question comments; severity triage | Separates PR-problems from system-problems; teaches in review | Review round C converts rejection into collaboration |

## Self-assessment protocol

Monthly: pick three rows, do the named artifact/drill fresh (not from memory of last time), grade honestly, log it. The gap pattern *between* rows is your study plan — e.g., strong navigation + weak testing means you read more than you verify; flip the ratio.
