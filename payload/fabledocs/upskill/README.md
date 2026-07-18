# Payload CMS — Upskill Curriculum

A training lab built from the Payload CMS monorepo (`payload-monorepo` v4.0.0-beta.0) for one specific learner: a **junior fullstack JS engineer** (React/Node/TS CRUD experience) who wants to reach mid-level fast, build senior judgment, and pass interviews for mid-level fullstack roles.

Every module teaches two things at once:

1. **This codebase** — where things live, how its real flows work, with exact file/line anchors.
2. **The transferable skill** — why the pattern exists, its failure modes, and how to talk about it in an interview.

## What this repo is

Payload is an open-source, TypeScript-first headless CMS and application framework that installs natively into a Next.js app. A single **config object** (collections, globals, fields, access functions, hooks) drives everything: the database schema, REST API, GraphQL API, a typed Local API, and a React Server Components admin panel. It is a pnpm/Turbo **monorepo**: the core engine lives in [packages/payload](../../packages/payload), the admin UI in [packages/ui](../../packages/ui), the Next.js binding in [packages/next](../../packages/next), and databases are pluggable adapters ([packages/db-mongodb](../../packages/db-mongodb), [packages/db-postgres](../../packages/db-postgres), [packages/drizzle](../../packages/drizzle)) behind one `payload.db` interface. Auth (JWT + sessions + API keys), document versioning/drafts, uploads with image processing, a job queue, localization, and a rich-text editor (Lexical) are all first-party subsystems — which makes this one repo a tour of nearly every backend and frontend concept a mid-level interview covers.

## How to use it

| Time budget | Path |
| --- | --- |
| One weekend | [00-fast-track.md](00-fast-track.md) |
| Two weeks (interview soon) | [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md) |
| Eight weeks (deep upskill) | Modules 01 → 05 in order, one per week-ish; module 06 tickets woven throughout; module 08 in the final two weeks |
| Ongoing contribution | Module 06 + [07-career-and-collaboration](07-career-and-collaboration/README.md), returning to 03/05 as reference |

### Recommended paths by profile

- **Brand-new junior**: 00 → 01 (all) → 02 → 04 (drills) → 06/01-good-first-tickets. Skip 03/06-architecture-critique until later.
- **Junior with React/Node familiarity**: 00 → 01/05-key-flows → 03 → 04 → 05 → 06.
- **Mid-level, new to this repo**: 01/01-system-map + 01/05-key-flows → 03/05-pattern-catalog → 03/06-architecture-critique → 06/02+03.
- **Senior doing architecture review**: 01/01 → 03/06 → [09-reference/risk-register.md](09-reference/risk-register.md).
- **Candidate with an interview in two weeks**: go directly to [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md). It schedules everything else.

## Conventions

- **File anchors**: `[file.ts](../../packages/payload/src/file.ts#L10-L20)` or `path:lines`. Line numbers were confirmed against the working tree on 2026-07-11; if the repo has moved, search for the quoted identifier.
- **Fake code**: every snippet not from this repo starts with `// Illustrative fake code: not from this repo`. Everything else is real.
- **Verification labels**: commands are marked **verified** (actually run) or **inferred** (read from manifests/docs but not executed). This suite was authored docs-only — most run commands are *inferred* from [package.json](../../package.json) and [CLAUDE.md](../../CLAUDE.md). See [09-reference/verification-log.md](09-reference/verification-log.md).
- **Suspicions vs facts**: anything not proven by reading or running is labeled *investigate* or *possible risk*, never asserted as a bug.
- **Drills & self-grading**: most sections end with a task and a Basic/Solid/Strong rubric. Grade yourself honestly; "Strong" answers are the mid-level interview bar.

## The mindset ladder

- **Junior asks**: "How do I make it work?"
- **Mid-level asks**: "Is this the right pattern? What breaks it?"
- **Senior asks**: "What does this commit us to, who pays the cost, and how do we reduce the risk?"

Interviews for mid-level roles test exactly the second and third questions. When a doc here asks "what do seniors notice?" — that is interview prep, not decoration.

## Map of the curriculum

| Module | What you get |
| --- | --- |
| [00-fast-track.md](00-fast-track.md) | Weekend orientation: run it, trace two flows, make one safe change |
| [01-codebase-cartography](01-codebase-cartography/README.md) | System map, reading order, glossary, tooling map, 7 key flows |
| [02-stack-and-language-mastery](02-stack-and-language-mastery/README.md) | Node/TS/React-RSC mental models anchored to real files |
| [03-architecture-and-patterns](03-architecture-and-patterns/README.md) | Layers, persistence, authz, async, 16 pattern cards, critique |
| [04-code-reading-gym](04-code-reading-gym/README.md) | Annotation drills, trace tables, fake-code contrasts, review katas |
| [05-quality-engineering](05-quality-engineering/README.md) | Testing, debugging, performance, security, observability |
| [06-contribution-practice](06-contribution-practice/README.md) | 18 junior tickets, 12 mid tickets, 6 senior projects, katas |
| [07-career-and-collaboration](07-career-and-collaboration/README.md) | Review mindset, PRs/RFCs, maintainer communication |
| [08-interview-prep](08-interview-prep/README.md) | 50+ question cards, system design walkthrough, STAR stories, cram plan |
| [09-reference](09-reference/command-cheatsheet.md) | Commands, risk register, rubrics, verification log |
