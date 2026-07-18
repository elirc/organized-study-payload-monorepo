# Framework Mental Models — Next.js, RSC, and the Admin UI

## The mental model

React Server Components split one tree across two runtimes. **Server components** run once per request on the server, can touch the DB, and serialize their output; **client components** (`'use client'`) hydrate in the browser and hold interactivity. Props crossing the boundary must be serializable — no functions, no class instances. Payload's admin panel is one of the largest open RSC apps you can read.

## Where this repo uses it

### One catch-all route serves everything

The whole REST API is a handler factory exported for every method ([packages/next/src/routes/rest/index.ts#L50-L61](../../../packages/next/src/routes/rest/index.ts#L50-L61)); the admin UI is a catch-all page under [packages/next/src/views](../../../packages/next/src/views). Users' apps contain only thin re-exports (see [app/(payload)](../../../app)). **Transferable idea**: ship a framework inside a framework by owning one route segment, not by forking the host.

### Server-computed form state

Instead of client-side schema duplication, the admin form asks the server "given these values, what is the state of every field?" — [buildFormState.ts#L88-L219](../../../packages/ui/src/utilities/buildFormState.ts#L88-L219). Conditions (`admin.condition`), validation, and field permissions evaluate server-side where the sanitized config lives; the client is a reducer + merge ([Form/index.tsx#L248](../../../packages/ui/src/forms/Form/index.tsx#L248), [mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts)).

- Why: config contains functions (validators, conditions) that **cannot** be serialized to the client.
- Cost: a network round-trip per meaningful change; hence debouncing and perf test suites ([test/field-perf](../../../test/field-perf), [test/form-state](../../../test/form-state)).
- Security: a server function is an unauthenticated-by-default HTTP surface; note the explicit `canAccessAdmin` guard at [buildFormState.ts#L67](../../../packages/ui/src/utilities/buildFormState.ts#L67). *Every* server function must re-auth — grep for other handlers in [packages/ui/src/utilities](../../../packages/ui/src/utilities) and verify the pattern holds (drill below).

### The import map

Config lets users reference custom React components. RSC can't serialize component functions from server config to client — so Payload generates an **import map** (a build artifact mapping string paths → module imports; generator: [test/generateImportMap.ts](../../../test/generateImportMap.ts)). Transferable: when a serialization boundary can't carry a value, carry a *name* and resolve it on the other side (same trick as DI containers and RPC method tables).

### Client/server hygiene rules (from [CLAUDE.md](../../../CLAUDE.md))

- No `export *` barrels — they break tree-shaking and can drag server code into client bundles.
- Server components import client components via `exports/client/index.js`, not relative paths — relative imports don't respect `'use client'` in production builds.
- Dev doesn't catch these; `pnpm prepare-run-test-against-prod` + `pnpm dev:prod <suite>` does.

**Senior noticing**: these rules exist because the failure is *environmental* (prod-only). When a rule seems pedantic, look for the invisible failure it prevents.

### React fundamentals in the wild

- State placement: form fields subscribe to context selectors rather than prop-drilling ([packages/ui/src/forms/Form/context.ts](../../../packages/ui/src/forms/Form/context.ts)).
- Memoization discipline: repo rule — never pass inline object/array literals to hooks that memo on them ([CLAUDE.md](../../../CLAUDE.md) shows the `useHierarchyDrawer` example).
- Stale closures: the submit callback's dependency array in [Form/index.tsx#L248-L380](../../../packages/ui/src/forms/Form/index.tsx#L248-L380) is long for a reason; a missing dep here = saving stale values.

## Pitfall checklist

- [ ] Passing a function/component through server→client props (use the import map / named registry instead).
- [ ] A server function without its own auth check (compare against [buildFormState.ts#L67](../../../packages/ui/src/utilities/buildFormState.ts#L67)).
- [ ] `use client` sprinkled to "fix" an error, silently moving heavy logic (and secrets access!) client-side.
- [ ] Testing only in dev mode; RSC boundary bugs are prod-build bugs.
- [ ] Effects for derived state — the form reducer derives; effects here are for subscriptions.

## Drills

1. Pick any admin field component, e.g. [packages/ui/src/fields/Text](../../../packages/ui/src/fields/Text). Identify: server or client? How does it read its value, and what triggers a server round-trip?
2. Grep `'use server'` / `ServerFunction` in [packages/ui/src](../../../packages/ui/src); list three server functions and verify each one authenticates. Report any that don't as *investigate* (that's a real contribution candidate).
3. Explain to a rubber duck why the import map must be **generated** rather than written by hand, and what breaks when it's stale.

Self-grade — Basic: you can define the RSC boundary. Solid: you can explain server-authoritative form state and its cost. Strong: you can argue when you'd choose this design vs client-side react-hook-form + zod duplication, with the drift/security tradeoff.

## Interview angle

1. *"Explain Server Components vs SSR."* — SSR renders HTML from client-runnable code; RSC splits the module graph itself. Cite the exports/client discipline. → [08-interview-prep/02-frontend-framework-questions.md](../08-interview-prep/02-frontend-framework-questions.md) Q1.
2. *"Where does validation live in your forms?"* — server-authoritative story (Q4).
3. *"How do you keep a client bundle small in a huge app?"* — explicit export maps, no barrels, prod-mode testing (Q7).
4. *"Design a plugin system for UI components."* — import-map/name-resolution pattern (Q8).
