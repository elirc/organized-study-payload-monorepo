# 08 — Interview Prep

Target: **mid-level fullstack JS roles**. Over 60% of the question cards here anchor to real code in this repo, so you practice answering with evidence instead of definitions.

## How mid-level loops usually run

1. **Screen** (30-45m): resume walk + one technical topic + a small coding exercise.
2. **Technical deep-dive** (60m): your past work, probed for depth — this is where repo-anchored stories shine.
3. **Practical coding** (60-90m): build/debug something real; narration matters as much as code.
4. **System design** (45-60m): mid-level bar = coherent data model, API, and failure-mode awareness; not planet-scale.
5. **Behavioral** (45m): STAR stories; conflict, ambiguity, mistakes.

## The golden rule

**Answer with a concrete example, a tradeoff, and a failure mode — never just a definition.**

Definition-only: "JWTs are signed tokens for stateless auth."
Mid-level: "JWTs are signed claims — Payload signs the user id plus a session id and stores that in an HttpOnly cookie. The interesting tradeoff is revocation: pure-stateless can't log users out server-side, so Payload checks the token's session id against a sessions array on the user record — you pay a DB read per request to buy revocability. The failure mode I'd watch: rotating the signing secret logs out every user at once."

That's the same fact, plus evidence ([jwt.ts#L104-L114](../../../packages/payload/src/auth/strategies/jwt.ts#L104-L114)), a tradeoff, and a failure mode. Every card in this module trains that shape.

## Files

| File | Contents |
| --- | --- |
| [01-js-ts-node-deep-dive.md](01-js-ts-node-deep-dive.md) | 14 cards: event loop, async, closures, TS |
| [02-frontend-framework-questions.md](02-frontend-framework-questions.md) | 12 cards: React/RSC/forms/perf |
| [03-api-and-data-modeling-questions.md](03-api-and-data-modeling-questions.md) | 14 cards: REST, authz, schema, transactions, caching |
| [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md) | Full whiteboard walkthrough: "design a headless CMS" + 4 variations |
| [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md) | 4 timed debugging sims + 3 review sims with rubrics |
| [06-behavioral-star-stories.md](06-behavioral-star-stories.md) | 9 STAR worksheets sourced from module 06 work |
| [07-two-week-cram-plan.md](07-two-week-cram-plan.md) | Day-by-day plan with checkpoints |

## How to practice

Cards: read the question, answer **aloud, 90 seconds**, then compare against the junior/mid/senior contrast. Track cards you fumbled; re-do them two days later. Rehearse with the repo open — pointing at real code during a virtual interview (when asked "have you seen this in practice?") is devastatingly effective.
