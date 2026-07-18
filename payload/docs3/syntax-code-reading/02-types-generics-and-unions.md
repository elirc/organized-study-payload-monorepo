# Types, Generics, And Unions

## Object Type Aliases

```ts
type GetOptions = {
  params?: Record<string, unknown>
} & RequestInit
// GetOptions starts with an optional "params" property.
// The & means "and also include all properties from RequestInit."
// So a GetOptions object may contain params, headers, signal, body, etc.
```

Source: [packages/ui/src/utilities/api.ts:1-5].

## Tuple Return Types

```ts
type Result = [
  {
    data: any
    isError: boolean
    isLoading: boolean
  },
  {
    setParams: React.Dispatch<unknown>
  },
]
// This is a tuple: an array with fixed positions.
// Position 0 is state. Position 1 is actions.
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:11-20].

That explains this return:

```ts
return [{ data, isError, isLoading }, { setParams }]
// The first object matches Result[0].
// The second object matches Result[1].
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:103-110].

## Function Type Alias

```ts
type UsePayloadAPI = (url: string, options?: Options) => Result
// A function that takes url and optional options, then returns the Result tuple.
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:22-29].

## Generics In Operation Functions

```ts
export const findOperation = async <
  TSlug extends CollectionSlug,
  TSelect extends SelectFromCollectionSlug<TSlug>,
>(
  incomingArgs: Arguments,
): Promise<PaginatedDocs<TransformCollectionWithSelect<TSlug, TSelect>>> => {
  // TSlug is the collection slug type.
  // TSelect is the select-shape type for that collection.
  // The Promise result uses both, so selected fields influence the returned document type.
}
```

Source: [packages/payload/src/collections/operations/find.ts:60-65].

## Discriminated Union Actions

```ts
export type UPDATE = {
  path: string
  type: 'UPDATE'
} & Partial<FormField>
// The "type" property identifies the action kind.
// Partial<FormField> means any FormField properties may be included, but none are required.
```

Source: [packages/ui/src/forms/Form/types.ts:178-181].

```ts
export type REPLACE_STATE = {
  optimize?: boolean
  sanitize?: boolean
  state: FormState
  type: 'REPLACE_STATE'
}
// This action must carry a full replacement state.
// optimize and sanitize are optional because of the ?.
```

Source: [packages/ui/src/forms/Form/types.ts:155-164].

Reducer code can then do:

```ts
switch (action.type) {
  case 'ADD_ROW': {
    const { blockType, path, rowIndex: rowIndexFromArgs, subFieldState = {} } = action
    // TypeScript knows action is the ADD_ROW shape inside this case.
  }
}
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:18-24].

## Optional Properties

```ts
type Options = {
  initialData?: any
  initialParams?: unknown
}
// ? means callers may omit these properties.
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:22-25].

## Exercise

Open `packages/payload/src/collections/operations/create.ts` lines 45-69.

Answer:

1. Which properties are required?
2. Which properties are optional?
3. What does the generic return type preserve?

Self-grade:

- `collection`, `data`, and `req` are required in `Arguments<TSlug>` [packages/payload/src/collections/operations/create.ts:45-60].
- Properties with `?`, such as `autosave`, `depth`, `draft`, and `populate`, are optional [packages/payload/src/collections/operations/create.ts:45-62].
- `TransformCollectionWithSelect<TSlug, TSelect>` preserves the selected collection/result shape [packages/payload/src/collections/operations/create.ts:64-69].

