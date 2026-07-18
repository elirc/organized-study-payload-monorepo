# Skill Improvement Feature Set Plan

This plan proposes a large learning-oriented feature set for the software program. The goal is to turn the current docs into an active training system that helps a developer practice code reading, implementation, debugging, review, and architectural explanation inside the real Payload repo.

## Product Goal

Build a "Skill Coach" mode that turns this repository into a guided practice environment. Instead of only reading docs, the learner receives missions, opens relevant files, answers prompts, makes small changes, gets rubric-based feedback, and tracks skill growth over time.

## Target Skills

- Syntax fluency: TypeScript, JSX, hooks, async handlers, reducers, object spread, imports, and generics.
- Architecture tracing: generated route to Next adapter to UI or operation to database adapter.
- Safe implementation: preserving access control, request context, select narrowing, and package ownership.
- Debugging: turning a bug report into a route/data/state/operation investigation.
- Code review: writing evidence-based review notes with file paths and line numbers.
- Communication: explaining the change in junior, mid-level, and senior language.

## Feature Set Requirements

### 1. Guided Mission Runner

Create an interactive mission runner that reads mission definitions from docs and presents them as step-by-step tasks.

Requirements:

- Mission cards grouped by level: syntax, junior, mid-level, senior, and full-stack story.
- Each mission includes objective, files to inspect, prompts, hints, expected evidence, and self-grade rubric.
- Missions can be marked as not started, in progress, blocked, done, or needs review.
- Each mission stores notes, answers, confidence score, and follow-up questions.
- The runner links directly to local file paths and line references.

Example mission:

```text
Trace admin collection list rendering.
Open generated admin page, RootPage, server List view, UI List view, and findOperation.
Write one sentence for each layer explaining ownership and failure mode.
```

### 2. Code Reading Workspace

Add a workspace view that helps the learner read a feature across multiple files.

Requirements:

- Pin a "reading stack" of files for one feature.
- Add labels for each file: route, adapter, UI, provider, operation, adapter, test.
- Let the learner write a plain-English translation beside selected snippets.
- Provide syntax tags such as destructuring, generic, hook, async, reducer, access, query, and response.
- Save "unknown syntax" notes and convert them into drills.

Example workflow:

```text
Select `packages/ui/src/forms/Form/fieldReducer.ts`.
Highlight an object-spread update.
Tag it as reducer + immutability.
Write: "This returns a new form state without mutating the previous state."
```

### 3. Practice Drill Engine

Turn the existing syntax drills into repeatable exercises.

Requirements:

- Drill types: multiple choice, short answer, trace the flow, explain the line, identify the owner layer, and write a review comment.
- Show answer only after the learner submits an attempt.
- Store attempts over time so repeated mistakes become recommended practice.
- Include "near miss" feedback, not only pass/fail.
- Add spaced repetition for weak tags such as generics, hooks, access control, or route handling.

Example drill:

```text
Question: Why does this user-facing local API call pass `overrideAccess: false`?
Expected answer: It keeps collection access rules active for the current user instead of bypassing them.
```

### 4. Story Builder And Implementation Coach

Create a feature-story workflow for larger practice tasks.

Requirements:

- Generate a story from a template: user goal, owning layer, candidate files, acceptance criteria, risk checklist, and tests.
- Ask the learner for a two-sentence implementation plan before coding starts.
- Require the learner to classify the change as UI-only, server view, operation, endpoint, adapter, or cross-layer.
- Provide checkpoints before risky edits, such as generated routes, access control, request creation, or database behavior.
- After completion, ask for a short retrospective: what changed, what test proved it, and what concept improved.

Example story:

```text
As an admin, I want a saved list query preset so I can return to common filtered views.
This likely touches list query UI, server-side preference loading, and persistence.
Acceptance criteria must include URL state, access-aware reads, and tests.
```

### 5. Evidence-Based Review Coach

Add a review mode that teaches the learner to critique code like a maintainer.

Requirements:

- Input can be a changed file list, diff, or manually selected files.
- The coach prompts for findings in this order: correctness, security, data access, performance, tests, maintainability.
- Each finding must include file path, line number, risk, and suggested fix.
- Include examples of strong and weak review comments.
- Track whether the learner finds known seeded issues in practice diffs.

Example review prompt:

```text
This diff adds a local API call in an admin view. Check whether access, user context, and request context are preserved.
```

### 6. Debugging Lab

Create simulated bug reports that require tracing through the repo.

Requirements:

- Bug reports include symptoms, reproduction steps, expected behavior, and misleading clues.
- Learner must write a hypothesis, inspect files, update the hypothesis, and propose the fix.
- Labs cover admin list state, REST route handling, form validation, access control, uploads, and database adapters.
- Each lab includes an answer key that explains the shortest reliable debugging path.

Example lab:

```text
Bug: A filtered admin list shows too many documents for a non-admin user.
Trace: list view read arguments -> findOperation access -> query constraint merge.
```

### 7. Progress Dashboard

Add skill tracking so practice becomes visible.

Requirements:

- Track completed missions, weak tags, streak, confidence, and last practiced date.
- Show skill categories: syntax, React, Next routing, Payload operations, access control, testing, architecture.
- Show "next best mission" based on weak tags and current level.
- Display evidence, not vanity metrics: number of traced flows, review comments written, bugs debugged, and tests explained.

### 8. Learning Journal

Extend the existing journal idea into a structured learning log.

Requirements:

- Daily entry template: what I read, what confused me, what I can now explain, what I will practice next.
- Automatically link entries to missions and file references.
- Let the learner promote a journal note into a reusable flashcard or drill.
- Include "explain it to a junior developer" and "explain it to a senior reviewer" prompts.

## Data Model Sketch

Possible collections or local JSON schemas:

- `missions`: title, level, tags, files, prompts, hints, rubric, related resources.
- `attempts`: mission ID, answers, score, confidence, timestamps, notes.
- `drills`: prompt, expected answer, tags, source file references, difficulty.
- `stories`: user story, acceptance criteria, implementation plan, status, verification.
- `reviewFindings`: diff ID, file path, line, severity, finding, recommendation.
- `journalEntries`: date, summary, confusion points, concepts learned, next practice.

## Milestones

### Milestone 1: Static Training Index

- Add a generated index that lists all learning docs, missions, tags, and file references.
- No interactive UI yet.
- Success: learner can find the next mission by skill and difficulty.

### Milestone 2: Mission Runner MVP

- Add mission status, notes, and self-grade forms.
- Store progress locally in JSON or a lightweight collection.
- Success: learner can complete a mission and resume later.

### Milestone 3: Drill Engine

- Convert existing syntax drills into structured prompts.
- Add answer reveal, scoring, and weak-tag tracking.
- Success: repeated practice recommends drills based on mistakes.

### Milestone 4: Story Builder

- Add large user-story practice flows with acceptance criteria and verification prompts.
- Success: learner can plan and execute a cross-layer feature without losing ownership boundaries.

### Milestone 5: Review And Debug Labs

- Add seeded review diffs and simulated bug reports.
- Success: learner can practice maintainer-style judgment before working on real PRs.

### Milestone 6: Dashboard And Journal

- Add progress analytics, journal templates, and "next best mission" recommendation.
- Success: learner sees concrete skill growth and always has a clear next step.

## Risk Checklist

- Do not make the coach replace reading real code; every mission should cite exact files.
- Do not reward speed over evidence; scores should favor correct reasoning and verification.
- Do not hide answer keys too deeply; self-study needs fast feedback.
- Do not encourage edits to generated files unless the mission is explicitly about generation.
- Do not train unsafe patterns around access control, request context, or server/client boundaries.

## Definition Of Done

The feature set is successful when a learner can:

- Open the dashboard and choose a skill-appropriate mission.
- Trace a real Payload feature across route, server, UI, operation, and database layers.
- Complete drills that reinforce weak syntax and architecture tags.
- Build a small feature story with clear acceptance criteria and tests.
- Write a review comment grounded in file and line evidence.
- Explain what improved in their own words after each session.
