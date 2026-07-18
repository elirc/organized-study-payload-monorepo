# Reading Syntax Like A Map

When you read this codebase, split each file into four syntax layers:

1. Imports: what this file depends on.
2. Types: what shapes are legal.
3. Local variables/functions: what data is prepared.
4. Return/export: what this file gives to the rest of the system.

Example from `Button`:

```tsx
'use client'
// This directive tells Next/React this file runs as a client component.

import React, { Fragment } from 'react'
// Default import: React.
// Named import: Fragment.

import type { Props } from './types.js'
// Type-only import: erased at runtime.
// This means Props is for TypeScript checking, not JavaScript execution.
```

Source: [packages/ui/src/elements/Button/index.tsx:1-4].

## The Reading Loop

Use this loop whenever a file feels intimidating:

1. Circle every `import type`. These are compile-time-only dependencies.
2. Circle every `export`. These are the public API of the file.
3. Find the first real function body.
4. Rewrite destructuring into plain property access.
5. Rewrite conditionals into "if this, then that."
6. Find the final `return`.

Example:

```tsx
export const Button: React.FC<Props> = (props) => {
  const { id, type = 'button', children, disabled, el = 'button' } = props
  // export const: other files can import Button.
  // React.FC<Props>: Button is a React component whose props must match Props.
  // type = 'button': default value if props.type is undefined.
  // el = 'button': default rendered element if props.el is undefined.
}
```

Source: [packages/ui/src/elements/Button/index.tsx:59-85].

## Translate Dense Syntax

Dense:

```tsx
const classes = [
  baseClass,
  className && className,
  icon && `${baseClass}--icon`,
]
  .filter(Boolean)
  .join(' ')
```

Readable translation:

```tsx
const classes = [
  baseClass,                         // Always include "btn".
  className && className,            // Include custom class only when it exists.
  icon && `${baseClass}--icon`,      // Include "btn--icon" only when icon exists.
]
  .filter(Boolean)                   // Remove false, undefined, null, and empty values.
  .join(' ')                         // Turn the array into a className string.
```

Source: [packages/ui/src/elements/Button/index.tsx:93-106].

## Syntax Patterns You Will See Constantly

- Object destructuring with defaults: `const { type = 'button' } = props` [packages/ui/src/elements/Button/index.tsx:59-85].
- Optional chaining: `state[path]?.rows?.length` safely handles missing values [packages/ui/src/forms/Form/fieldReducer.ts:23-26].
- Object spread: `{ ...options, credentials: 'include' }` copies existing properties and overrides/adds new ones [packages/ui/src/utilities/api.ts:28-31].
- Array spread: `[...(state[path]?.rows || [])]` copies an array or starts empty [packages/ui/src/forms/Form/fieldReducer.ts:26-26].
- Computed property names: ``[`${path}.${rowIndex}.id`]`` creates an object key from variables [packages/ui/src/forms/Form/fieldReducer.ts:52-67].
- Generic function syntax: `<TSlug extends CollectionSlug, TSelect extends SelectFromCollectionSlug<TSlug>>` connects input types to output types [packages/payload/src/collections/operations/find.ts:60-65].

## Extra Example: Read One Line Three Ways

When syntax feels crowded, translate it through three passes: JavaScript meaning, TypeScript meaning, and Payload/React meaning.

```tsx
const field = useFormFields(([fields]) => (fields && fields?.[path]) || null)
```

Source: [packages/ui/src/forms/useField/index.tsx:50-50].

JavaScript pass:

- `([fields]) => ...` receives an array/tuple and names the first item `fields`.
- `fields && ...` only continues if `fields` is truthy.
- `fields?.[path]` safely reads a property whose key is stored in the `path` variable.
- `|| null` gives a fallback when no field exists.

React pass:

- `useFormFields(...)` is a hook.
- The callback selects only the field value needed by this component.
- A narrower selector can avoid rerenders that would happen if the component subscribed to all form fields.

Payload pass:

- `path` is the form field path, such as `title` or `blocks.0.heading`.
- The selected value is the current form state for that field.

## Reinforcement Links

- MDN destructuring reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring
- TypeScript Everyday Types: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
- React Learn overview: https://react.dev/learn
