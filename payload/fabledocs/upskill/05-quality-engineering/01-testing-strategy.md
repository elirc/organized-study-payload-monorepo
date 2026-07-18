# Testing Strategy

## The layers (and what belongs at each)

| Layer | Runner | Lives | Belongs here | Does NOT belong |
| --- | --- | --- | --- | --- |
| Unit | Vitest (`pnpm run test:unit`, **inferred**) | `*.spec.ts` next to source, e.g. [getSafeFilename.spec.ts](../../../packages/payload/src/uploads/getSafeFilename.spec.ts), [cookies.spec.ts](../../../packages/payload/src/auth/cookies.spec.ts) | Pure logic: filename sanitizing, cookie strings, mime validation | Anything needing a DB |
| Integration | Vitest (`pnpm run test:int <suite>`) | [test/<feature>/int.spec.ts](../../../test) | Operations against a *real* database via `initPayloadInt` ([test/__helpers/shared/initPayloadInt.ts](../../../test/__helpers/shared/initPayloadInt.ts)); REST via `NextRESTClient` | Pixel/UI concerns |
| DB matrix | same, `test:int:postgres` / `:sqlite` | same suites | Adapter-contract conformance | — |
| Component | `test:components` (**inferred**) | ui package | Isolated React behavior | Full-app flows |
| E2E | Playwright (`test:e2e[:headed]`) | [test/<feature>/e2e.spec.ts](../../../test) | Admin-panel user journeys | Logic already covered below |
| Type tests | tstyche (`test:types`) | [tstyche.config.json](../../../tstyche.config.json) | Generic inference, select-projection types | Runtime behavior |

**The load-bearing idea**: each `test/<feature>/` dir contains a *bootable mini-CMS* (`config.ts`) shared by the dev server (`pnpm run dev <feature>`), integration tests, and e2e tests. Reproduction environment = test fixture = documentation of the feature. Steal this structure for your own projects.

## Test-quality rules this repo enforces ([CLAUDE.md](../../../CLAUDE.md), testing section)

- Tests clean up what they create (tracked-IDs array + `afterEach` deletion) — suites share DBs; leftover docs = cross-test flake.
- One behavior per test; names start with "should".
- No conditionals in tests; no `try/finally` in e2e (Playwright hooks instead).
- Slugs centralized in a `shared.ts` per suite ([test/access-control/shared.ts](../../../test/access-control/shared.ts)) so collections and tests can't drift apart.

## Isolation, time, and randomness

- **DB isolation**: in-memory MongoDB by default; Postgres via Docker (`pnpm docker:start`). Suites boot their own Payload instance ([int.spec.ts#L43-L47](../../../test/access-control/int.spec.ts#L43-L47)).
- **Auth in tests**: `overrideAccess` defaults let fixtures set up state fast, while the behavior under test runs with `overrideAccess: false` — be deliberate about which mode each call uses; mixing them up produces tests that pass while the product is broken.
- **Time**: lockout (`lockUntil`) and schedule tests depend on clocks — prefer injecting/awaiting real state transitions over sleeping (see Kata 4 in [review katas](../04-code-reading-gym/04-review-katas.md)).
- **Randomness**: version IDs are uuid/db-generated; assert on relationships (`parent`, counts), not literal IDs.

## What NOT to test

- The framework re-tested through your app config (Payload's own suites cover operations; *your* project tests your access functions and hooks).
- Generated artifacts (`payload-types.ts`) — test the generator's effect (type tests), not the file contents.
- Implementation details of walkers — assert on operation outputs.

## Flake prevention checklist

- [ ] No `sleep`; await a condition or event.
- [ ] Every created doc deleted in `afterEach` (repo rule).
- [ ] No dependence on doc ordering unless explicitly sorted.
- [ ] Parallel-unsafe suites (shared globals) don't mutate the same fixture docs.
- [ ] DB-matrix aware: don't assert SQL-only shapes (child-table IDs) in shared tests.

## Interview angle

*"How do you structure tests for a fullstack app?"* — describe the pyramid **with this twist**: integration tests over a real DB are the primary layer here because the product *is* config→DB behavior; unit tests only for pure logic; e2e thin. Being able to argue *why the middle layer dominates* (cheap real-DB boot via in-memory Mongo; contract must hold across 3 engines) beats reciting the pyramid. → [08-interview-prep/05-debugging-and-code-review-rounds.md](../08-interview-prep/05-debugging-and-code-review-rounds.md).

**Drill**: open [test/access-control/int.spec.ts](../../../test/access-control/int.spec.ts) and classify five tests by which validation/authz layer (from [03-.../03-validation-auth-and-permissions.md](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)) each one pins. Strong: you find one test that would still pass if row-level filtering broke — and say what's missing.
