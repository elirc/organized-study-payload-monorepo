# Two-Week Cram Plan

Assumes ~2.5h/day weekdays, ~5h weekend days, interview at the end of week 2. Everything references files in this suite. **Aloud** means spoken, standing up, timed — reading silently does not build interview performance.

## Week 1 — Build the evidence base

**Day 1** — [00-fast-track.md](../00-fast-track.md) steps 1-3: run the repo, trace Flow 1 and Flow 2 with the code open. Aloud: 3-minute repo summary (fast-track §5).
**Day 2** — [05-key-flows.md](../01-codebase-cartography/05-key-flows.md) Flows 3 & 5 (access-as-query, jobs). Cards: [JS deep-dive](01-js-ts-node-deep-dive.md) Q1-Q5 aloud.
**Day 3** — [03-validation-auth-and-permissions.md](../03-architecture-and-patterns/03-validation-auth-and-permissions.md) + its drill. Cards: [API/data](03-api-and-data-modeling-questions.md) Q1-Q4. Aloud: the JWT golden-rule answer ([README](README.md)).
**Day 4** — [02-data-model-and-persistence.md](../03-architecture-and-patterns/02-data-model-and-persistence.md) + Flow 4. Cards: API Q5-Q8. Write the Flow-1 lifecycle from memory (reading-order drill).
**Day 5** — [04-side-effects-async-and-reliability.md](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md) + outbox drill on paper. Cards: JS Q6-Q7, API Q11-Q12.
**Day 6 (weekend)** — **Mock system design #1**: [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md) full 40-minute run, aloud, recorded. Review recording against the rubric (painful, essential). Then pattern catalog cards 1-8 ([05-pattern-catalog.md](../03-architecture-and-patterns/05-pattern-catalog.md)).
**Day 7 — checkpoint** — Self-assessment: Can you (a) narrate Flow 1 and Flow 3 cold, (b) answer API Q1/Q2/Q5 at mid-level per the contrasts, (c) state the golden rule answer shape without notes? Any "no" → repeat that day's material. Light day otherwise: draft STAR stories 1, 2, 9 ([06-behavioral-star-stories.md](06-behavioral-star-stories.md)).

## Week 2 — Perform under time

**Day 8** — **Timed debugging round A** (25 min, [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md)). Review against rubric. Cards: frontend Q1-Q6 ([02-frontend-framework-questions.md](02-frontend-framework-questions.md)).
**Day 9** — **Timed debugging round C** (the honesty one). Cards: frontend Q7-Q12, JS Q8-Q11. Rehearse stories 1-3 aloud, 2-minute cap each.
**Day 10** — **Review rounds A + C** (from the same file). Cards: API Q9-Q10, Q13-Q14. Fix your weakest 5 cards from the fumble list.
**Day 11** — **Mock system design #2**: variation prompt 1 (multi-tenancy) as the main exercise + 10-minute deltas of variations 3 & 4. Rehearse stories 4-6.
**Day 12** — Teach-back day (the strongest retention tool): explain access-as-query, the transaction model, and the versions model to a person or a recorded rubber duck, 5 minutes each, no notes. Cards: your 10 weakest, re-done.
**Day 13 (weekend)** — Full dress rehearsal: 90-second self-intro (use story 1) → 3 random cards from each file (have someone pick) → debugging round B cold → 20-minute mini system design (variation 2). Then *stop by early evening*.
**Day 14 — checkpoint & rest** — Morning only: re-read your STAR story sheets and the [golden rule](README.md); skim your fumble list. Checkpoint: stories under 2 minutes? Design run hits Solid on the rubric? Debugging narration leads with hypothesis structure? Afternoon: rest. Cramming past this point trades composure for trivia — bad trade.

## Rules of the two weeks

- Every answer aloud, timed, in the answer-evidence-tradeoff-failure-mode shape. No silent studying after Day 3.
- Keep a **fumble list** (card + what you missed); re-do fumbles at +2 days spacing.
- If time collapses, the irreducible core: Flows 1/2/3, API Q1-Q5, one recorded system-design run, stories 1/2/9.
