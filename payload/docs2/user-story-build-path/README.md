# User Story Build Path

This suite gives you ten real tickets to build in this Payload CMS monorepo. The stories escalate from small UI edits to full-stack and architectural changes. They are grounded in the admin list, REST endpoint, form, hook, access, and database patterns inspected in this repo [packages/ui/src/views/List/index.tsx:40-352] [packages/next/src/views/List/index.tsx:84-430] [packages/payload/src/utilities/handleEndpoints.ts:63-283] [packages/payload/src/collections/operations/find.ts:60-360].

Difficulty progression:

- Stories 1-3: edit existing UI or labels in one or two files.
- Stories 4-5: add UI behavior that reads existing data.
- Stories 6-7: add state or endpoint behavior.
- Stories 8-9: full-stack changes touching UI, Next integration, operations, and persistence.
- Story 10: architectural work involving performance/security design.

A story is done when every acceptance criterion is independently verified, the change follows existing ownership boundaries, and you can explain which files own UI, state, API, operation, and persistence behavior. For example, a list feature should preserve server-side select narrowing and access-aware local API calls [packages/next/src/views/List/index.tsx:257-280] [packages/next/src/views/List/index.tsx:328-344].

Use Claude or ChatGPT to get unstuck without asking for the answer:

```text
I'm working on Story X. I'm stuck on Y. Here is what I've tried: Z.
Don't give me the solution. Ask me questions that help me figure it out.
Please point me to the relevant file or line range only if my current mental model is wrong.
```

Before implementing any story, read the listed files and write a two-sentence plan in your own words. That habit matters more than speed.

## Example Two-Sentence Plans

Small UI story:

```text
I will start in the existing UI component and identify whether the label or state comes from props, context, or server data. I will change only the owner component, then verify the affected admin screen still renders and no unrelated provider state changed.
```

Endpoint story:

```text
I will trace the generated route into the Next REST adapter, then into `handleEndpoints`, before touching the collection endpoint or operation. I will preserve request creation, endpoint matching, access behavior, and response headers, then add the smallest integration test that proves the new behavior.
```

Full-stack list story:

```text
I will split the work into server data preparation in `packages/next`, client state/rendering in `packages/ui`, and operation behavior in `packages/payload` only if needed. I will verify that access-aware reads and select narrowing still match the existing list view pattern.
```

## Extra Acceptance-Criteria Examples

Good acceptance criteria are observable:

- The list view displays the new control only when the collection supports the feature.
- Changing the control updates the URL query state and survives reload.
- The server read uses `overrideAccess: false` for user-facing data.
- The feature has one focused test at the lowest layer that proves the behavior.
- A reviewer can explain the owning layer for every changed file.

Weak acceptance criteria are vague:

- Make the UI better.
- Add filtering.
- Clean up the code.
- Make it faster.
