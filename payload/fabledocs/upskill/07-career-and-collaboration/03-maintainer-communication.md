# Maintainer Communication

The repo has an explicit issue guide ([ISSUE_GUIDE.md](../../../ISSUE_GUIDE.md)) and contribution guide ([CONTRIBUTING.md](../../../CONTRIBUTING.md)) — read both before your first interaction. The meta-skill: **maintainer attention is the scarcest resource in open source; every message should reduce their work, not transfer yours.**

## Asking for help without outsourcing thinking

Bad: "Transactions aren't working, help?"
Good: "On standalone MongoDB, my afterChange hook's `payload.update` persists even when the operation later throws. I've read initTransaction.ts and see `beginTransaction` requires adapter support — is the expected behavior on standalone Mongo (no replica set) that operations run non-atomically, and is that documented anywhere I missed?"

The good version: states environment, shows what you read (with paths), proposes a hypothesis, asks a *decidable* question.

## Bug reports: the minimal-repro standard

This repo makes great repros cheap: a `test/<suite>` directory (config + failing int test) *is* the gold-standard report. Structure:

1. **Expected vs actual**, one line each.
2. **Repro**: version (`4.0.0-beta.x`), DB adapter + version, minimal config diff from `test/_community`, steps or failing test.
3. **What you ruled out** ("repros on mongo and postgres; only when `versions.drafts` enabled").
4. No speculation in the title; findings labeled as observations.

## Proposing a feature

Lead with the problem, not the solution. Show you searched (closed issues, discussions). Offer the smallest viable version and offer to build it. Expect "no" gracefully — a maintained "no" beats an unmaintained "yes" (every feature is a forever-cost across 5 adapters — see the [RFC adapter-impact section](02-writing-prs-and-rfcs.md)).

## Responding to review

- Every comment gets a response: fixed (link commit), pushback (with evidence), or question.
- Batch pushes; don't force-push over review history mid-review (squash happens at merge anyway per repo flow).
- Disagreement formula: restate their concern accurately → your evidence (anchor/test/measurement) → "your call" on taste issues, hold firm with data on correctness.
- If a reviewer is wrong: prove it with a *test*, not prose. "I added a test in commit X that shows the current behavior already handles this" ends debates kindly.

## Templates

**Question**: context (what I'm building) → what I tried (paths read, code run) → precise question → what I'll do with the answer.
**Repro report**: expected/actual → env matrix → minimal config/test → ruled-out list.
**Feature proposal**: problem + evidence → smallest solution → alternatives → offer to implement + maintenance note.
**Review response (pushback)**: "You're right that X is a risk. I tested Y (link): Z happens. Given that, I'd keep the current shape — but happy to change if you're weighing something I'm missing."

## Drill

Take your Scenario-3 experiment result (from [debugging](../05-quality-engineering/03-systematic-debugging.md)) and write it as a full issue using the repro standard. Grade — Solid: someone could act on it without asking you anything. Strong: a maintainer could paste your test into [test/queues](../../../test/queues) unchanged.
