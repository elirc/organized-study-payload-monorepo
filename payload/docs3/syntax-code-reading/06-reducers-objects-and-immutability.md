# Reducers, Objects, And Immutability

## Reducer Shape

```ts
export function fieldReducer(state: FormState, action: FieldAction): FormState {
  switch (action.type) {
    case 'ADD_ROW': {
      // Return a new FormState for this action.
    }
  }
}
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:15-20].

Reducer rules:

- Input: current `state` and an `action`.
- Output: next `state`.
- Do not mutate the original state unless you are very sure the pattern allows it. This reducer usually returns new objects and arrays [packages/ui/src/forms/Form/fieldReducer.ts:52-69].

## Switch/Case Blocks

```ts
case 'ADD_ROW': {
  const { blockType, path, rowIndex: rowIndexFromArgs, subFieldState = {} } = action
  // This block handles only ADD_ROW actions.
  // rowIndex: rowIndexFromArgs renames action.rowIndex to rowIndexFromArgs.
  // subFieldState = {} gives a default empty object.
}
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:20-24].

## Optional Chaining And Fallbacks

```ts
const rowIndex =
  typeof rowIndexFromArgs === 'number' ? rowIndexFromArgs : state[path]?.rows?.length || 0
// If caller gave a row index, use it.
// Otherwise, use the current rows length.
// If rows are missing, fall back to 0.
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:23-25].

## Array Copy And Splice

```ts
const withNewRow = [...(state[path]?.rows || [])]
// Copy existing rows into a new array.
// If no rows exist, copy an empty array.

withNewRow.splice(rowIndex, 0, newRow)
// Insert newRow at rowIndex.
// 0 means remove zero existing items.
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:26-37].

## Object Spread And Computed Keys

```ts
const newState: FormState = {
  ...remainingFields,
  ...flattenRows(path, siblingRows),
  [`${path}.${rowIndex}.id`]: {
    initialValue: newRow.id,
    valid: true,
    value: newRow.id,
  },
  [path]: {
    ...state[path],
    disableFormData: true,
    rows: withNewRow,
    value: siblingRows.length,
  },
}
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:52-67].

Syntax meaning:

- `...remainingFields` copies properties into the new object.
- `...flattenRows(...)` copies flattened row field state.
- ``[`${path}.${rowIndex}.id`]`` creates a dynamic key such as `blocks.0.id`.
- `[path]` creates another dynamic key from the field path.
- `...state[path]` copies the previous parent field state before overriding some properties.

## Reduce Syntax

```ts
newState = Object.entries(newState).reduce((acc, [path, fieldState]) => {
  // acc is the object being built.
  // [path, fieldState] destructures one Object.entries pair.
  acc[path] = fieldState
  return acc
}, {})
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:96-129].

## Deep Copy Syntax

```ts
const newRow = deepCopyObjectSimpleWithoutReactComponents(newRows[rowIndex])
// Duplicate object data without keeping references to the old row object.

const newRowID = new ObjectId().toHexString()
// Generate a fresh ID for the duplicated row.
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:144-153].

## Loop Syntax

```ts
for (const key of Object.keys(newRowState).filter((key) => key.endsWith('.id'))) {
  const idState = newRowState[key]
  // Loop over nested id fields only.
}
```

Source: [packages/ui/src/forms/Form/fieldReducer.ts:170-179].

## Exercise

Open `packages/ui/src/forms/Form/fieldReducer.ts` lines 233-258.

Explain how `MOVE_ROW` works.

Self-grade:

- It separates top-level row state from remaining fields [packages/ui/src/forms/Form/fieldReducer.ts:233-238].
- It removes a row from one index and inserts it at another using `splice` [packages/ui/src/forms/Form/fieldReducer.ts:238-246].
- It returns a new state with `remainingFields`, flattened moved rows, and an updated parent `[path]` field [packages/ui/src/forms/Form/fieldReducer.ts:248-257].

