# Annotated Code Walkthroughs

## Walkthrough 1: Reading `usePayloadAPI`

```tsx
export const usePayloadAPI: UsePayloadAPI = (url, options = {}) => {
  // Export a custom hook whose signature must match UsePayloadAPI.
  // options defaults to an empty object if omitted.

  const { initialData, initialParams = {} } = options
  // Destructure options.
  // initialParams defaults to {}.

  const { i18n } = useTranslation()
  // Read translation/i18n context.

  const [data, setData] = useState(initialData || {})
  const [params, setParams] = useState(initialParams)
  const [isLoading, setIsLoading] = useState(!initialData)
  const [isError, setIsError] = useState(false)
  // Four pieces of hook-owned state.

  const { code: locale } = useLocale()
  // Rename code to locale while destructuring.

  const hasInitialized = useRef(false)
  // Mutable ref that survives renders without causing rerenders.
}
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:29-39].

```tsx
const search = qs.stringify(
  {
    locale,
    ...(typeof params === 'object' ? params : {}),
  },
  {
    addQueryPrefix: true,
  },
)
// Build a query string.
// Always include locale.
// Spread params only when params is an object.
// addQueryPrefix means the result starts with "?".
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:40-48].

```tsx
useEffect(() => {
  if (initialData && !hasInitialized.current) {
    hasInitialized.current = true
    return
  }
  // If server already gave initial data, skip the first fetch once.

  const abortController = new AbortController()
  // Used to cancel fetch when dependencies change or component unmounts.

  const fetchData = async () => {
    setIsError(false)
    setIsLoading(true)
    // Start loading state.

    try {
      const response = await requests.get(`${url}${search}`, {
        headers: { 'Accept-Language': i18n.language },
        signal: abortController.signal,
      })
      // Await HTTP response with language and cancellation signal.

      if (response.status > 201) {
        setIsError(true)
      }
      // Mark error for non-success-ish statuses.

      const json = await response.json()
      setData(json)
      setIsLoading(false)
      // Store parsed response and stop loading.
    } catch (error) {
      if (!abortController.signal.aborted) {
        setIsError(true)
        setIsLoading(false)
      }
      // Ignore abort errors; show errors for real failures.
    }
  }
}, [url, locale, search, i18n.language, initialData])
```

Source: [packages/ui/src/hooks/usePayloadAPI.ts:50-101].

## Walkthrough 2: Reading A Thin Route Handler

```ts
export const findHandler: PayloadHandler = async (req) => {
  // Export a handler function typed as PayloadHandler.

  const collection = getRequestCollection(req)
  // Read the collection matched by handleEndpoints.

  const { depth, draft, joins, limit, page, pagination, populate, select, sort, trash, where } =
    parseParams(req.query)
  // Convert raw query params into operation arguments.

  const result = await findOperation({
    collection,
    depth,
    draft,
    joins,
    limit,
    page,
    pagination,
    populate,
    req,
    select,
    sort,
    trash,
    where,
  })
  // Delegate real CMS behavior to the operation layer.

  return Response.json(result, {
    headers: headersWithCors({ headers: new Headers(), req }),
    status: httpStatus.OK,
  })
  // Return JSON response with CORS headers.
}
```

Source: [packages/payload/src/collections/endpoints/find.ts:10-38].

## Walkthrough 3: Reading The Button Render Switch

```tsx
let buttonElement
// Declare a variable that will later hold JSX.

switch (el) {
  case 'anchor':
    buttonElement = (
      <a {...buttonProps} href={!isDisabled ? url : undefined}>
        <ButtonContents icon={icon} loading={loading} showTooltip={showTooltip} tooltip={tooltip}>
          {children}
        </ButtonContents>
      </a>
    )
    break
  // If el is "anchor", render a literal <a>.

  case 'link':
    buttonElement = (
      <Link {...buttonProps} href={to || url} prefetch={false}>
        <ButtonContents icon={icon} loading={loading} showTooltip={showTooltip} tooltip={tooltip}>
          {children}
        </ButtonContents>
      </Link>
    )
    break
  // If el is "link", render the project's Link component.

  default:
    const Tag = el
    buttonElement = (
      <Tag ref={ref} {...buttonProps}>
        <ButtonContents icon={icon} loading={loading} showTooltip={showTooltip} tooltip={tooltip}>
          {children}
        </ButtonContents>
      </Tag>
    )
    break
  // Otherwise, treat el as the tag/component to render.
}
```

Source: [packages/ui/src/elements/Button/index.tsx:144-198].

## Walkthrough 4: Reading An Operation Destructure

```ts
const {
  collection: { config: collectionConfig },
  collection,
  currentDepth,
  depth,
  disableErrors,
  draft: draftsEnabled,
  includeLockStatus: includeLockStatusFromArgs,
  joins,
  limit,
  overrideAccess,
  page,
  pagination = true,
  populate,
  select: incomingSelect,
  showHiddenFields,
  sort: incomingSort,
  trash = false,
  where,
} = args
```

Source: [packages/payload/src/collections/operations/find.ts:80-99].

How to read it:

```ts
collection: { config: collectionConfig }
// Pull args.collection.config into a local variable named collectionConfig.

draft: draftsEnabled
// Pull args.draft into a local variable named draftsEnabled.

includeLockStatus: includeLockStatusFromArgs
// Rename args.includeLockStatus to make it clear this value came from args.

pagination = true
// If args.pagination is undefined, use true.

trash = false
// If args.trash is undefined, use false.
```

