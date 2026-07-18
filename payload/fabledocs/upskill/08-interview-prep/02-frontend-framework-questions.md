# Frontend / Framework — 12 Question Cards

## Q1: "Server Components vs SSR — what's actually different?"
Testing: RSC mental model. Anchor: the admin panel ([packages/ui](../../../packages/ui)) + client-export discipline ([CLAUDE.md](../../../CLAUDE.md)).
Junior: "both render on the server."
Mid: SSR renders client code to HTML once, then hydrates all of it; RSC splits the *module graph* — server components' code never ships, props crossing to client components must serialize.
Senior: consequences — no functions across the boundary (hence Payload's import map), bundle wins measured, and the failure mode: boundary violations that only appear in prod builds.
Follow-up: "how would you pass a validation function from server config to a client form?" → you can't; carry a *name* and resolve it (import map, [generateImportMap.ts](../../../test/generateImportMap.ts)) or evaluate server-side (form state).

## Q2: "Where should form state live?"
Testing: state architecture. Anchor: reducer-held field state ([Form/index.tsx#L248](../../../packages/ui/src/forms/Form/index.tsx#L248)), server-computed validity ([buildFormState.ts#L88](../../../packages/ui/src/utilities/buildFormState.ts#L88)).
Junior: useState per field or "use react-hook-form".
Mid: values client-side for latency; validation/conditions server-side when rules live in server config — one source of truth beats duplicated schemas.
Senior: the merge problem — server responses racing local keystrokes need reconciliation ([mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts)); names the offline/latency cost honestly.

## Q3: "How do you avoid unnecessary re-renders in a huge form?"
Testing: React perf fundamentals. Anchor: field components subscribe via context selectors ([forms/Form/context.ts](../../../packages/ui/src/forms/Form/context.ts)); memoization rule in [CLAUDE.md](../../../CLAUDE.md) (no inline literals to memoizing hooks).
Junior: "use React.memo".
Mid: subscription granularity — a field re-renders on *its* slice, not the whole form; stable references for hook args.
Senior: measure first (React profiler), and the systemic fix: schema size is a perf input in schema-driven UIs ([debugging Scenario 5](../05-quality-engineering/03-systematic-debugging.md)).

## Q4: "Client-side validation, server-side validation, or both?"
Anchor: server-authoritative form state ([Flow 7](../01-codebase-cartography/05-key-flows.md)).
Junior: "both, for UX and security."
Mid: server is the *only* trustworthy layer; the question is whether the client layer is duplicated code (drifts) or derived/fetched (Payload round-trips instead of duplicating).
Senior: cost model — round-trip latency + chattiness vs schema-drift bugs; picks per product (offline-first flips the answer); either way the *server function itself re-authenticates* ([buildFormState.ts#L67](../../../packages/ui/src/utilities/buildFormState.ts#L67)).

## Q5: "What are stale closures and how have you hit one?"
Anchor: the long dep arrays around [Form/index.tsx#L248-L544](../../../packages/ui/src/forms/Form/index.tsx#L248-L380).
Junior: definition.
Mid: submit callback capturing old state; fixed via deps/refs/functional updates.
Senior: architectural avoidance — read from a store/contextRef at call time (`contextRef.current.submit` at [Form/index.tsx#L893](../../../packages/ui/src/forms/Form/index.tsx#L893)) instead of capturing values.

## Q6: "How would you implement conditional fields (show X when Y set)?"
Testing: applied design. Anchor: `admin.condition` evaluated server-side during form-state build.
Junior: `{y && <FieldX/>}` in the component.
Mid: conditions as config data evaluated centrally, so API/UI agree on visibility; hidden ≠ unauthorized.
Senior: the security nuance — visibility is UX; *field access* is enforcement (field-level access in walkers); and lifecycle: what happens to X's *value* when hidden (kept? cleared? validated?) — the edge juniors never mention.

## Q7: "Your prod build renders a blank admin page; dev is fine. Go."
Testing: debugging RSC bundling. Anchor: [CLAUDE.md](../../../CLAUDE.md) RSC rules; `pnpm dev:prod`.
Mid: suspect client/server boundary violations (barrel exports, relative client imports); binary-search recent changes; reproduce with the prod-mode harness.
Senior: prevention — lint the boundary ([packages/eslint-plugin](../../../packages/eslint-plugin)), CI prod-mode smoke test.

## Q8: "Design a plugin system where plugins add UI components."
Anchor: import map + config-injection ([pattern 7 & 14](../03-architecture-and-patterns/05-pattern-catalog.md)).
Junior: "pass components as props."
Mid: registry pattern; names resolved to modules at build time when serialization boundaries intervene.
Senior: versioning the registry contract; what happens on missing/stale entries (fail loud at build vs runtime).

## Q9: "How do you fetch data in modern React apps?"
Anchor: admin views fetch in RSC and pass props; client mutations via server functions; REST for the public API.
Junior: useEffect + fetch.
Mid: server-first (RSC/loaders) for reads, mutations through actions/functions with revalidation; client cache (React Query) when interactivity demands.
Senior: consistency framing — who owns cache invalidation after a mutation; Payload's admin sidesteps by re-fetching form state server-side per change.

## Q10: "Accessibility in a component library — what do you actually do?"
Anchor: [test/a11y](../../../test/a11y) suite exists; UI elements in [packages/ui/src/elements](../../../packages/ui/src/elements).
Junior: "add aria labels."
Mid: semantics first (buttons are buttons), focus management in drawers/modals, keyboard paths tested; automated checks in e2e.
Senior: a11y as *tested contract* (the suite), not a sweep at the end.

## Q11: "Optimistic UI — when and how?"
Anchor: contrast — Payload's admin is *pessimistic* (server round-trips) by design; document locking ([locked-documents](../../../packages/payload/src/locked-documents)) + stale-data checks ([buildFormState.ts#L93-L105](../../../packages/ui/src/utilities/buildFormState.ts#L93-L105)) protect concurrent editors.
Mid: optimistic for high-confidence, low-conflict mutations (likes); pessimistic for conflict-prone editing.
Senior: conflict-handling spectrum: last-write-wins → stale-detection → locks → CRDTs, priced by product needs.

## Q12: "How do you ship a component library without breaking consumers?"
Anchor: explicit `exports` maps per package; semver discipline; codemods ([packages/codemod](../../../packages/codemod)).
Mid: public API = exports map; everything else is private; changesets/conventional commits drive versions.
Senior: deprecation windows, codemods for mechanical migrations, and *type-level* compatibility testing (tstyche) since types are API.
