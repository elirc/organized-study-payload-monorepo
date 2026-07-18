# Writing PRs & RFCs

## PR titles and commits (repo rules)

Conventional Commits, enforced by convention and squash-merge ([CLAUDE.md](../../../CLAUDE.md)): `<type>(<scope>): <lowercase title>` — `fix(ui): json field type ignoring editorOptions`. First branch commit matches the PR title; the PR title becomes the permanent commit message, so write it for `git log` readers, not for the reviewer.

## PR description template (use every time)

```markdown
## What
One paragraph: the behavior change, user-visible first.

## Why
Link the issue. If no issue: the problem, with a repro or anchor
(e.g. handleEndpoints.ts#L106 copies `data.depth` into fallbackLocale).

## How
Bullet the approach. Name the pattern followed
("same shape as the existing X in path/to/file").

## How tested
- [ ] `pnpm run test:int <suite>` (name it) — new tests: <list>
- [ ] DB matrix if adapter-relevant (`test:int:postgres`)
- [ ] `pnpm dev:prod <suite>` if bundling/RSC touched

## Risks & rollback
What could break, who's affected, how to revert (flag? config? plain revert?).

## Follow-ups
What you deliberately did NOT do, so scope-creep questions have answers.
```

The **Risks & rollback** section is what separates mid-level PRs from junior PRs. Reviewers relax when the author demonstrates they've thought about blast radius.

## When to RFC instead

RFC first when: touching a public contract (Access type, adapter interface, REST shapes), adding a dependency, cross-package changes, or anything with migration implications. A PR that *should have been an RFC* wastes everyone's time in review.

## RFC template (tailored to this repo)

```markdown
# RFC: <name>

## Problem
Evidence-first: anchors, issue links, measurements. One paragraph.

## Goals / non-goals
Non-goals stop scope debates before they start.

## Proposal
Design with code sketches (labeled illustrative). Name which existing
patterns it follows (config injection? adapter method? hook?).

## Contract changes
Exactly which public types/endpoints change; semver impact; codemod need
(the repo ships packages/codemod for this).

## Adapter impact
New payload.db methods? Optional or required? What do db-mongodb,
drizzle-based adapters, and third parties each need to do?

## Migration & rollout
Flagged? Plugin-first? Expand/contract phases for schema.

## Test strategy
Which suite(s); the one test that proves the core claim.

## Alternatives considered
Including "do nothing" — steelmanned.

## Open questions
```

The **adapter impact** section is this repo's special sauce — every core proposal pays a ×5 adapter tax ([pattern 4](../03-architecture-and-patterns/05-pattern-catalog.md)); RFCs that ignore it get bounced.

## Drill

Write the PR description for Ticket 1 (method-override fix) and the RFC for Kata 2 (outbox). Grade — Solid: templates filled with real anchors. Strong: your risks section names a consumer you checked ([packages/ui Relationship field](../../../packages/ui/src/fields/Relationship) uses the override path) and your RFC's alternatives section is genuinely persuasive *against* your own proposal in one scenario.
