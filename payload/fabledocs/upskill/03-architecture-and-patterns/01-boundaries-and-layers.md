# Boundaries & Layers

## The four layers

```
Transport   packages/next (HTTP/RSC) · packages/graphql · Local API entry
   │   owns: parsing, routing, status codes, cookies      must not own: business rules
   ▼
Operations  packages/payload/src/{collections,globals,auth}/operations
   │   owns: use-case sequence — transaction, access, hooks, versions
   ▼        must not own: SQL, React, HTTP shapes
Domain glue fields walkers, access executor, hooks contract
   │   owns: field-tree traversal, validation, field access
   ▼
Adapters    payload.db (drizzle/mongoose) · email · storage · kv
        owns: persistence/IO mechanics       must not own: authorization, hooks
```

Evidence that the layering is real:
- Transport is thin: the REST catch-all is ~50 lines ([packages/next/src/routes/rest/index.ts#L8-L61](../../../packages/next/src/routes/rest/index.ts#L8-L61)); routing + `req` construction happen in [handleEndpoints.ts#L134-L182](../../../packages/payload/src/utilities/handleEndpoints.ts#L134-L182); every verb converges on the same operations.
- Operations never import drizzle/mongoose — they call `payload.db.*` ([create.ts#L312-L317](../../../packages/payload/src/collections/operations/create.ts#L312-L317)), the **contract** defined at [database/types.ts](../../../packages/payload/src/database/types.ts).
- Adapters never check `req.user`. Grep proof: `executeAccess` has no callers under [packages/drizzle](../../../packages/drizzle).

## Good boundaries worth imitating

1. **The adapter contract**: five databases behind one interface; features negotiate capabilities (no `beginTransaction` → transactions silently off, [initTransaction.ts#L23-L34](../../../packages/payload/src/utilities/initTransaction.ts#L23-L34)). *Cost*: the contract is wide (~40 methods) and every new core feature (joins, drafts querying, `findDistinct`) must be added to every adapter — the price of pluggability is N implementations per feature.
2. **Three APIs, one choke point**: REST/GraphQL/Local all call the same operations, so access control and hooks can't diverge per protocol. This is the single most quotable design fact in the repo.
3. **Auth strategies as plugins**: `req.user` resolution is a strategy list ([executeAuthStrategies.ts](../../../packages/payload/src/auth/executeAuthStrategies.ts)); JWT, API-key, and custom strategies are peers.

## Boundary leaks and tensions (real, verified)

1. **`overrideAccess` defaults differ by entry point**: REST passes `false`; Local API defaults `true`. The *same operation* is safe or unsafe depending on caller — a contract subtlety that the repo itself flags as its top security guidance ([CLAUDE.md](../../../CLAUDE.md) "Building server functions… Always use `overrideAccess: false` and pass the `user`").
2. **Side effects inside the operation sequence**: verification email is sent mid-transaction ([create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362)). The operation layer owns "what happens"; arguably a post-commit dispatcher should own "when". See [04-side-effects-async-and-reliability.md](04-side-effects-async-and-reliability.md).
3. **The `?? (() => true)` at the queue endpoint** ([run.ts#L24](../../../packages/payload/src/queues/endpoints/run.ts#L24)) duplicates a default that [config/defaults.ts#L57-L61](../../../packages/payload/src/config/defaults.ts#L57-L61) already guarantees — two files must agree for the endpoint to be safe. Defense-in-depth would fail *closed* (`?? (() => false)`), not open. *Possible risk*, catalogued in the [risk register](../09-reference/risk-register.md).
4. **UI knows operation semantics**: form state's `checkForStaleData`/`originalUpdatedAt` ([buildFormState.ts#L93-L105](../../../packages/ui/src/utilities/buildFormState.ts#L93-L105)) couples the UI layer to persistence timestamps. Pragmatic, but it means changing update semantics touches `ui`.

## What each concept word means here

- **Invariant**: "every DB write in one request shares `req.transactionID`" — held by convention (pass `req` everywhere), not by types. Conventions-as-invariants are where bugs live; that's why "forgot to pass `req`" is the classic Payload bug.
- **Ownership**: `shouldCommit` ([create.ts#L73](../../../packages/payload/src/collections/operations/create.ts#L73)) — whoever *starts* the transaction commits it; nested operations must not.
- **Contract**: `Access` returns `boolean | Where` ([executeAccess.ts#L16](../../../packages/payload/src/auth/executeAccess.ts#L16)) — every consumer (find's combineQueries, permission evaluation for the UI) must handle both shapes forever.

## Drill

Find one more leak candidate yourself: search for `payload.db.` calls **outside** operations/adapters (e.g. in hooks or UI utilities). For each hit, decide: justified fast-path or layering violation? Write two sentences per hit.

Self-grade — Basic: you can draw the four layers. Solid: you can give one leak with its file anchor and say who pays the cost. Strong: you can argue *for* one of the leaks (pragmatism, performance) and *against* it (drift risk) — that both-sides fluency is the mid-level interview bar.

## Interview angle

"Describe the architecture of a codebase you know" → four layers + the one-choke-point fact + one leak you'd fix. Delivered with anchors, that's a senior-flavored answer. Cross-link: [08-interview-prep/04-system-design-from-this-repo.md](../08-interview-prep/04-system-design-from-this-repo.md).
