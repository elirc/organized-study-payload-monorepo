# Syntax Code Reading

This folder is a syntax-first learning path for reading this Payload codebase. The goal is not architecture first; it is learning how to decode the actual TypeScript, React, JSX, async, reducer, context, and object-spread syntax you will see every day in this repo.

Read in this order:

1. `00-reading-syntax-like-a-map.md`
2. `01-imports-exports-and-modules.md`
3. `02-types-generics-and-unions.md`
4. `03-react-jsx-and-components.md`
5. `04-hooks-context-and-state.md`
6. `05-async-requests-and-route-handlers.md`
7. `06-reducers-objects-and-immutability.md`
8. `07-annotated-code-walkthroughs.md`
9. `08-practice-drills.md`

The examples are real code from the repo. When you see a snippet, open the cited file and line range next to this guide. Your target skill is to look at code like `useCallback`, `Partial<FormField>`, `...options`, `case 'ADD_ROW'`, or `Response.json(...)` and know what the syntax is doing before you worry about the larger architecture.

Core syntax anchors used here:

- `packages/ui/src/elements/Button/index.tsx` for JSX, props, conditional rendering, arrays of class names, and polymorphic elements [packages/ui/src/elements/Button/index.tsx:29-220].
- `packages/ui/src/forms/Form/context.ts` for React contexts, selector hooks, exports, and typed hook signatures [packages/ui/src/forms/Form/context.ts:13-88].
- `packages/ui/src/forms/Form/fieldReducer.ts` for reducer syntax, switch/case, object spread, computed property names, arrays, and immutable state updates [packages/ui/src/forms/Form/fieldReducer.ts:18-260].
- `packages/ui/src/hooks/usePayloadAPI.ts` for client hooks, tuple return types, effects, abort controllers, and async requests [packages/ui/src/hooks/usePayloadAPI.ts:11-110].
- `packages/payload/src/collections/operations/find.ts` for generics, operation arguments, destructuring, access checks, and database calls [packages/payload/src/collections/operations/find.ts:38-222].

