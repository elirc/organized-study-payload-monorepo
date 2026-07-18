# Async, Requests, And Route Handlers

## Async Function Syntax

```ts
export const findHandler: PayloadHandler = async (req) => {
  const collection = getRequestCollection(req)
  const result = await findOperation({ collection, req })
  return Response.json(result)
}
// async means the function returns a Promise.
// await pauses until findOperation resolves.
```

Source: [packages/payload/src/collections/endpoints/find.ts:10-38].

## Fetch Wrapper Syntax

```ts
get: (url: string, options: GetOptions = { headers: {} }): Promise<Response> => {
  let query = ''
  if (options.params) {
    query = qs.stringify(options.params, { addQueryPrefix: true })
  }
  return fetch(`${url}${query}`, {
    credentials: 'include',
    ...options,
  })
}
```

Source: [packages/ui/src/utilities/api.ts:23-32].

Syntax meaning:

- `options: GetOptions = { headers: {} }` gives the parameter a type and default value.
- `let query = ''` declares a variable that will change.
- `qs.stringify(...)` converts an object to a query string.
- `` `${url}${query}` `` is a template string.
- `{ credentials: 'include', ...options }` creates a new options object and copies caller options into it.

## POST/PATCH Wrapper Pattern

```ts
const headers = options && options.headers ? { ...options.headers } : {}
// If options.headers exists, copy it. Otherwise use an empty object.

const formattedOptions: RequestInit = {
  ...options,
  credentials: 'include',
  headers: { ...headers },
  method: 'PATCH',
}
// Build a normalized RequestInit object.
```

Source: [packages/ui/src/utilities/api.ts:34-47].

## Response Syntax

```ts
return Response.json(result, {
  headers: headersWithCors({
    headers: new Headers(),
    req,
  }),
  status: httpStatus.OK,
})
// Response.json(body, init) creates a JSON HTTP response.
// headersWithCors adds the CORS headers expected by Payload routes.
```

Source: [packages/payload/src/collections/endpoints/find.ts:32-38].

## Handler Builder Syntax

```ts
const handlerBuilder =
  (config: Promise<SanitizedConfig> | SanitizedConfig) =>
  async (request: Request, args: { params: Promise<{ slug?: string[] }> }): Promise<Response> => {
    const awaitedConfig = await config
    const awaitedParams = await args.params
    return handleEndpoints({ config, path, request })
  }
```

Source: [packages/next/src/routes/rest/index.ts:8-48].

Syntax meaning:

- This is a function returning another function.
- The first function receives Payload config.
- The second function is the actual Next route handler.
- `Promise<SanitizedConfig> | SanitizedConfig` means config can be a promise or an already available object.

## Try/Catch In Async Code

```ts
try {
  req = await createPayloadRequest({ canSetHeaders: true, config: incomingConfig, request })
  const response = await handler(req)
  return new Response(response.body, { status: response.status })
} catch (_err) {
  const err = _err as APIError
  return routeError({ collection, config: incomingConfig, err, req: req! })
}
```

Source: [packages/payload/src/utilities/handleEndpoints.ts:134-140] and [packages/payload/src/utilities/handleEndpoints.ts:264-282].

Syntax meaning:

- `try` contains the happy path.
- `catch` handles thrown errors.
- `_err as APIError` is a TypeScript assertion.
- `req!` is a non-null assertion. It tells TypeScript "trust me, req exists here."

## Exercise

Open `packages/payload/src/collections/endpoints/create.ts` lines 11-46.

Answer:

1. What does the handler await?
2. What JSON shape does it return?
3. What status code does it use?

Self-grade:

- It awaits `createOperation(...)` [packages/payload/src/collections/endpoints/create.ts:18-29].
- It returns `{ doc, message }` [packages/payload/src/collections/endpoints/create.ts:31-37].
- It uses `httpStatus.CREATED` [packages/payload/src/collections/endpoints/create.ts:38-44].

