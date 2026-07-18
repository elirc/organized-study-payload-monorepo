# Imports, Exports, And Modules

## Type-Only Imports

```ts
import type { FormField, FormState, Row } from 'payload'
// "import type" means these names exist only for TypeScript.
// They are not included in emitted JavaScript.
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:1-8].

Why it matters: if a symbol is only used as a type, this repo usually imports it with `import type`. That makes runtime bundles cleaner and avoids confusing server/client boundaries.

## Value Imports

```ts
import ObjectIdImport from 'bson-objectid'
import { dequal } from 'dequal/lite'
import { deepCopyObjectSimpleWithoutReactComponents } from 'payload/shared'
// These imports are runtime values.
// The reducer calls them while the app is running.
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:4-11].

## Import Aliasing By Convention

```ts
const ObjectId = 'default' in ObjectIdImport ? ObjectIdImport.default : ObjectIdImport
// Some packages export differently depending on module format.
// This line normalizes the import so later code can call new ObjectId().
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:13-13].

## Named Exports

```ts
export function fieldReducer(state: FormState, action: FieldAction): FormState {
  // "export function" makes this reducer importable by other files.
  // The parameters and return value are typed.
}
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:15-19].

## Export Lists

```ts
export {
  BackgroundProcessingContext,
  DocumentFormContext,
  FormContext,
  useForm,
  useFormFields,
}
// This file defines many local constants, then exports a curated public list.
```

Source: [packages/ui/src/forms/Form/context.ts:68-88].

## Default-Looking Package Imports

```tsx
import config from '@payload-config'
// This looks like a package import, but tsconfig maps it to ./test/_community/config.ts.
```

Source: [app/(payload)/api/[...slug]/route.ts:3-3] and alias source [tsconfig.base.json:33-36].

## Exercise

Open `packages/ui/src/hooks/usePayloadAPI.ts` lines 1-9.

Answer:

1. Which imports are type-only?
2. Which imports are runtime values?
3. Which import is a namespace import?

Self-grade:

- `import type React from 'react'` is type-only [packages/ui/src/hooks/usePayloadAPI.ts:1-2].
- `import * as qs from 'qs-esm'` is a namespace import [packages/ui/src/hooks/usePayloadAPI.ts:4-4].
- `useEffect`, `useRef`, `useState`, providers, and `requests` are runtime values [packages/ui/src/hooks/usePayloadAPI.ts:5-9].

## Extra Example: Sorting Imports By Runtime Risk

When you review imports, put each line into one of three buckets:

```ts
import type { SanitizedCollectionConfig } from 'payload'
import { createPayloadRequest } from 'payload'
import config from '@payload-config'
```

Bucket answers:

- Type-only: `SanitizedCollectionConfig`. It shapes TypeScript checking but should not affect runtime bundles.
- Runtime helper: `createPayloadRequest`. It executes while handling a request.
- Runtime config: `config`. It brings in the user's Payload config, which may include server-only code.

Why this matters in this repo:

- A type-only import accidentally written as a value import can pull code across a client/server boundary.
- A server-only config import inside a client component can break production bundling.
- A namespace import like `import * as qs from 'qs-esm'` means later calls are properties on that namespace, such as `qs.stringify(...)`.

Practice prompt:

Open any file under `packages/next/src/views`. Mark each import with `T` for type-only, `V` for runtime value, or `C` for config/server-only concern. Then ask: "Would this import still be safe if this file became a client component?"

Reinforcement links:

- TypeScript modules handbook: https://www.typescriptlang.org/docs/handbook/2/modules.html
- Next.js route handlers: https://nextjs.org/docs/app/getting-started/route-handlers
