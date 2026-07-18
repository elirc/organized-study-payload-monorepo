# Code Review Mindset

## The five layers (review in this order)

1. **Does it work?** — happy path, and the *denial* path (this repo: did you test with `overrideAccess: false`?).
2. **Is it correct?** — invariants held: `req` passed to nested ops, transaction ownership respected, access constraints AND-ed not OR-ed, autosave predicate intact.
3. **Will it stay correct?** — tests pin the behavior; conventions followed so the next change doesn't break it (self-cleaning tests, shared slugs).
4. **Does it fit?** — uses existing patterns (config injection, adapter contract, hooks) instead of inventing parallel machinery; right layer (no SQL in operations, no business rules in transport).
5. **Is it kind to future maintainers?** — naming per conventions (`is/has/can` booleans), object params, comments only where the "why" is non-obvious ([CLAUDE.md](../../../CLAUDE.md) commenting rules).

Layer-1 findings are cheap; layer-4/5 findings are where mid-level reviewers earn trust. Interviews ("review this code" rounds) grade the same ladder.

## Repo-specific review checklist

- [ ] Security: [pre-merge checklist](../05-quality-engineering/05-security-checklist.md) — especially any `overrideAccess`, new server functions, new endpoints.
- [ ] Transactions: every Local API call in hooks/new code passes `req`.
- [ ] Tests: new behavior has a suite; tests clean up (tracked IDs + afterEach); no sleeps/conditionals.
- [ ] Contracts: public types ([config/types.ts](../../../packages/payload/src/config/types.ts), adapter contract, REST shapes) unchanged — or the PR says loudly that they changed and why.
- [ ] DB matrix: behavior that touches adapters considered for mongo *and* SQL (child tables!).
- [ ] RSC hygiene: no `export *`, client imports via exports bundles, prod-mode tested if bundling touched.
- [ ] i18n: user-facing strings through translations, not literals.
- [ ] Conventional-commit title; scope matches the package.

## Comment phrasing that works

The formula: **observation → consequence → question/suggestion**. Never verdict-only.

> **Blocking, stated kindly**: "This `payload.find` runs without `overrideAccess: false`, so it returns docs the requesting user can't read (see the CLAUDE.md note on server functions). Could we pass the user through here? Happy to pair if the plumbing is awkward."

> **Important, with an out**: "Sending the email inside the transaction window means a failed commit still sends it. Fine if that's an accepted tradeoff — could we add a comment saying so, or move it after commit?"

> **Optional, clearly optional**: "Nit, feel free to ignore: `hasAccess` reads better than `flag` per the boolean-prefix convention."

> **Praise that teaches**: "Nice — including `transactionID` in the batch key here is what keeps privilege contexts from sharing a cache. Worth a comment so it survives refactors?"

Anti-patterns: "why didn't you just…", rewriting the PR in comments, blocking on taste, silent approval of code you didn't read (say what you *did* review).

## Drill

Review one real merged PR from the repo's history (pick a small `fix(ui)`). Write the review you *would* have left, then compare with what reviewers actually said. Grade — Solid: you found what they found. Strong: you found one thing they didn't *and* can defend why it matters (or why it was fine to skip).
