# Hooks, Context, And State

## `useState`

```tsx
const [showTooltip, setShowTooltip] = React.useState(false)
// showTooltip is the current value.
// setShowTooltip is the function that changes it.
// false is the initial value.
```

Source: [packages/ui/src/elements/Button/index.tsx:87-87].

## `useCallback`

```tsx
const setValue = useCallback(
  (e, disableModifyingForm = false) => {
    dispatchField({ type: 'UPDATE', path, value: val })
    if (!disableModifyingForm) {
      setModified(true)
    }
  },
  [setModified, path, dispatchField, disableFormData, hasRows],
)
// useCallback memoizes a function.
// The dependency array says when React should create a new version.
```

Source: [packages/ui/src/forms/useField/index.tsx:71-96].

## `useMemo`

```tsx
const result: FieldType<TValue> = useMemo(
  () => ({
    disabled: processing || initializing,
    path,
    setValue,
    value,
  }),
  [processing, setValue, value, path, initializing],
)
// useMemo memoizes a computed object.
// This is useful because object identity affects rerenders.
```

Source: [packages/ui/src/forms/useField/index.tsx:98-132].

## `useEffect`

```tsx
useEffect(() => {
  const abortController = new AbortController()
  // Create resource.

  if (url) {
    void fetchData()
  }

  return () => {
    abortController.abort()
    // Cleanup resource.
  }
}, [url, locale, search, i18n.language, initialData])
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:50-101].

## React Context Creation

```ts
const FormContext = createContext({} as Context)
const SubmittedContext = createContext(false)
const FormFieldsContext = createSelectorContext<FormFieldsContextType>([{}, () => null])
// Contexts provide shared values to descendants without prop drilling.
```

Source: [packages/ui/src/forms/Form/context.ts:13-25].

## Custom Context Hooks

```ts
const useForm = (): Context => use(FormContext)
// Read the full form context.

const useFormSubmitted = (): boolean => use(SubmittedContext)
// Read a boolean submitted state.

const useFormFields = <Value = unknown>(
  selector: (context: FormFieldsContextType) => Value,
): Value => useContextSelector(FormFieldsContext, selector)
// Read only a selected piece of form fields context.
```

Source: [packages/ui/src/forms/Form/context.ts:29-59].

## Selector Syntax

```tsx
const dispatchField = useFormFields(([_, dispatch]) => dispatch)
const field = useFormFields(([fields]) => (fields && fields?.[path]) || null)
```

Source: [packages/ui/src/forms/useField/index.tsx:49-50].

Syntax meaning:

- `([_, dispatch]) => dispatch` receives a tuple and returns only the dispatch function.
- `_` is a throwaway variable for the first tuple position.
- `([fields]) => ...` receives the same tuple and uses only the first position.
- `fields?.[path]` safely reads a dynamic key from the fields object.

## Exercise

Open `packages/ui/src/providers/ListQuery/index.tsx` lines 50-97.

Explain:

1. What state is created?
2. What function mutates it?
3. What dependencies could cause the callback to be recreated?

Self-grade:

- `query` state is created with `useState` [packages/ui/src/providers/ListQuery/index.tsx:50-59].
- `refineListData` mutates query and URL/drawer state [packages/ui/src/providers/ListQuery/index.tsx:61-87].
- Dependencies include `query`, defaults, `modifySearchParams`, callbacks, transition function, and router [packages/ui/src/providers/ListQuery/index.tsx:88-97].

## Extra Example: Dependency Arrays As A Contract

Read dependency arrays as a promise: "If any of these values change, React should rebuild this memoized function or value."

```tsx
const setValue = useCallback(
  (e, disableModifyingForm = false) => {
    dispatchField({ type: 'UPDATE', path, value: e })
  },
  [dispatchField, path],
)
```

Translation:

- `dispatchField` is included because the callback calls it.
- `path` is included because the callback reads it.
- `disableModifyingForm` is not included because it is a parameter, not an outside value.
- `e` is not included because it is also a parameter.

Common mistake to watch for:

```tsx
const params = { page: 1, limit: 10 }
const data = usePayloadAPI('/api/posts', { params })
```

If `params` is created inline on every render, a hook may treat it as a new object each time. Prefer a stable object when the hook depends on reference identity or stringified query state.

Study drill:

Open one hook-heavy file and draw two columns: "values created inside the callback" and "values captured from outside." Only the second column belongs in the dependency array.

Reinforcement links:

- React state: https://react.dev/learn/state-a-components-memory
- React effects: https://react.dev/learn/synchronizing-with-effects
