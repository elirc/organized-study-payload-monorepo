# Practice Drills

## Drill 1: Destructure By Hand

Open `packages/ui/src/elements/Button/index.tsx` lines 59-85.

Task: rewrite the destructuring as plain property reads.

Example answer style:

```ts
const id = props.id
const type = props.type === undefined ? 'button' : props.type
const buttonStyle = props.buttonStyle === undefined ? 'primary' : props.buttonStyle
```

Self-grade:

- You included defaults for `type`, `buttonStyle`, `el`, `iconPosition`, `margin`, and `size` [packages/ui/src/elements/Button/index.tsx:59-85].
- You did not invent defaults for props that have none.

## Drill 2: Explain A Class Name Builder

Open `packages/ui/src/elements/Button/index.tsx` lines 93-106.

Task: explain every entry in the `classes` array.

Self-grade:

- You mention that `.filter(Boolean)` removes falsey values.
- You mention that `.join(' ')` creates the final string.
- You identify which classes depend on `icon`, `children`, `size`, `tooltip`, `SubMenuPopupContent`, `margin`, and `loading` [packages/ui/src/elements/Button/index.tsx:93-106].

## Drill 3: Follow A Tuple

Open `packages/ui/src/forms/Form/context.ts` lines 52-67 and `packages/ui/src/forms/useField/index.tsx` lines 49-50.

Task: explain how `useFormFields(([_, dispatch]) => dispatch)` works.

Self-grade:

- You explain that `FormFieldsContext` is a tuple of `[FormState, Dispatch<FieldAction>]` [packages/ui/src/forms/Form/types.ts:260-263].
- You explain that `_` ignores the first tuple element.
- You explain that `dispatch` is selected to avoid subscribing to the full context [packages/ui/src/forms/Form/context.ts:57-59].

## Drill 4: Trace One Reducer Action

Open `packages/ui/src/forms/Form/fieldReducer.ts` lines 20-69.

Task: write a numbered explanation of `ADD_ROW`.

Self-grade:

- You mention action destructuring and default `subFieldState` [packages/ui/src/forms/Form/fieldReducer.ts:20-24].
- You mention row index fallback [packages/ui/src/forms/Form/fieldReducer.ts:23-25].
- You mention array copy and `splice` [packages/ui/src/forms/Form/fieldReducer.ts:26-37].
- You mention computed keys in `newState` [packages/ui/src/forms/Form/fieldReducer.ts:52-67].
- You mention the function returns a new state [packages/ui/src/forms/Form/fieldReducer.ts:69-69].

## Drill 5: Read Async Fetch Flow

Open `packages/ui/src/hooks/usePayloadAPI.ts` lines 50-101.

Task: mark each line as one of: setup, fetch, success, error, cleanup, dependency.

Self-grade:

- Setup includes initial-data skip and abort controller [packages/ui/src/hooks/usePayloadAPI.ts:50-58].
- Fetch includes `requests.get` and `await response.json()` [packages/ui/src/hooks/usePayloadAPI.ts:59-78].
- Error path ignores aborted requests [packages/ui/src/hooks/usePayloadAPI.ts:79-84].
- Cleanup aborts the controller [packages/ui/src/hooks/usePayloadAPI.ts:94-100].
- Dependencies are listed at the end [packages/ui/src/hooks/usePayloadAPI.ts:101-101].

## Drill 6: Read A Handler

Open `packages/payload/src/collections/endpoints/create.ts` lines 11-46.

Task: identify handler inputs, parsed query values, operation call, and response shape.

Self-grade:

- Input is `req` [packages/payload/src/collections/endpoints/create.ts:11-12].
- Query values come from `parseParams(req.query)` and `req.query.publishSpecificLocale` [packages/payload/src/collections/endpoints/create.ts:14-17].
- Operation call is `createOperation(...)` [packages/payload/src/collections/endpoints/create.ts:18-29].
- Response shape is `{ doc, message }` [packages/payload/src/collections/endpoints/create.ts:31-37].

## Drill 7: Decode A Generic

Open `packages/payload/src/collections/operations/find.ts` lines 60-65.

Task: explain each generic piece.

Self-grade:

- `TSlug extends CollectionSlug` means the slug must be a known collection slug.
- `TSelect extends SelectFromCollectionSlug<TSlug>` means select shape depends on the chosen collection.
- Return type wraps selected collection docs in `PaginatedDocs` [packages/payload/src/collections/operations/find.ts:60-65].

## Drill 8: Find Syntax You Do Not Know

Pick any one of these files:

- `packages/ui/src/views/List/index.tsx`
- `packages/next/src/views/Root/index.tsx`
- `packages/payload/src/utilities/handleEndpoints.ts`

Task:

1. Copy five lines you do not understand into your notes.
2. Label each unknown as TypeScript, React/JSX, async, object/array syntax, or Payload-domain syntax.
3. Use the earlier guides to decode it.
4. Write one question you would ask in code review.

Self-grade:

- You used exact file and line numbers.
- You separated syntax confusion from domain confusion.
- You wrote a question that can be answered by code evidence.

## Drill 9: Explain A Safe Local API Call

Open `packages/next/src/views/List/index.tsx` lines 328-344.

Task: explain why the call includes `overrideAccess: false`, `req`, and `user`.

Self-grade:

- You mention that `overrideAccess: false` preserves collection access rules.
- You mention that `req` carries request context such as payload, locale, headers, and auth.
- You mention that `user` makes access decisions user-aware.
- You can explain the risk of a user-facing read that accidentally bypasses access control.

## Drill 10: Turn A Diff Into A Learning Note

Pick a small future change you make in this repo.

Task:

1. Write the file path and line number you changed.
2. Write the syntax pattern you used, such as destructuring, generic type, context selector, async handler, or object spread.
3. Write the Payload ownership layer, such as generated route, Next adapter, UI, operation, or DB adapter.
4. Write one test or manual verification step.

Example answer style:

```text
File: packages/ui/src/providers/ListQuery/index.tsx
Syntax: useCallback dependency array and object spread
Layer: UI state provider
Verification: changed sort in list view and confirmed the URL query updated
```

Self-grade:

- The syntax note explains JavaScript/TypeScript mechanics.
- The ownership note explains where the behavior belongs.
- The verification step proves behavior instead of only saying "looks good."
