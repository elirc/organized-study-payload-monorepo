# Language & Runtime Model — Node, the Event Loop, and Async in Anger

## Mental model

Node runs your JS on one thread. `await` yields control; anything can happen between two lines separated by an `await` — including *another request mutating the same object you're holding*. Microtasks (promise continuations) run before macrotasks (timers, I/O callbacks). That's the whole model; everything below is this model colliding with real code.

## Where this repo uses it well

### 1. A transaction ID that is sometimes a Promise

[initTransaction.ts#L9-L35](../../../packages/payload/src/utilities/initTransaction.ts#L9-L35): `req.transactionID` can hold a **Promise** while the transaction is being created:

- L13-17: if another caller already started creating it, `await` that promise and return `false` — you're not the owner.
- L25-31: the creator assigns the promise first, then replaces it with the real ID when resolved.

This is a *mutex by convention*: because assignment is synchronous and the check happens before any `await`, two concurrent calls on the same `req` can't both become the transaction owner. The invariant: **exactly one caller per request commits**. Notice `shouldCommit` in [create.ts#L73](../../../packages/payload/src/collections/operations/create.ts#L73) — nested operations reuse the transaction and *don't* commit it (ownership).

**Failure mode**: code that reads `req.transactionID` and assumes it's a string will pass a Promise to the adapter. That's why the type is `string | number | Promise<...>` and adapters resolve sessions by ID.

### 2. Deliberately sequential awaits

[dataloader.ts#L91-L133](../../../packages/payload/src/collections/dataloader.ts#L91-L133): batched finds run in a `for...of` with `await` *one after another* — the comment says "so as to not hang transactions". Parallelizing (`Promise.all`) is usually the performance move, but here every query shares one DB session via `req.transactionID` (L108); a single connection can't multiplex transactional queries. **Serial vs parallel is a correctness decision, not just a speed one.**

Contrast: places without a shared transaction are free to parallelize. When you see sequential awaits in review, ask "shared resource, or accidental slowness?"

### 3. Lifting resolve/reject out of a callback API

[beginTransaction.ts#L27-L64](../../../packages/drizzle/src/transactions/beginTransaction.ts#L27-L64): Drizzle only offers `db.transaction(async (tx) => {...})` — commit on return, rollback on throw. Payload needs begin/commit/rollback across many files. Solution: start the callback, capture `tx`, and park the callback on a Promise whose `resolve`/`reject` are **lifted** into an outer `sessions[id]` map (L60-64). Committing later = calling the stored `resolve`. Also note L48-51: if the connection fails before the callback runs, a second promise (`transactionFailed`) prevents hanging forever — the kind of edge that separates senior code from clever code.

This is the "deferred" pattern; you'll also see it in test helpers and connection pools everywhere.

### 4. Error handling as control flow, with a catch-all boundary

Operations throw typed errors ([packages/payload/src/errors](../../../packages/payload/src/errors) — `Forbidden`, `ValidationError`, `LockedAuth`...), and the HTTP layer maps them to status codes in one place ([routeError.ts](../../../packages/payload/src/utilities/routeError.ts)). Every operation wraps in `try/catch` with [killTransaction](../../../packages/payload/src/utilities/killTransaction.ts) — rollback is centralized, not per-callsite.

**Sharp edge to know**: [jwt.ts#L127-L132](../../../packages/payload/src/auth/strategies/jwt.ts#L127-L132) swallows *all* token-verification errors (`catch (ignore)`) and returns anonymous/auto-login. Correct here (bad token = not logged in), but the pattern — a broad catch that converts every failure into a default — is one you should flag in review whenever the failure could mean something else (DB down ≠ bad token; *investigate* how findByID failures inside that try behave).

## Pitfall checklist (JS/Node, repo-anchored)

- [ ] Forgetting to pass `req` into a nested `payload.update()` inside a hook → runs **outside** the transaction; partial commits. (The #1 Payload-user bug.)
- [ ] `Promise.all` over queries sharing one transaction/session → deadlocks or interleaving errors ([dataloader.ts#L91](../../../packages/payload/src/collections/dataloader.ts#L91)).
- [ ] Floating promise for a side effect you needed to complete before commit (email at [create.ts#L352-L362](../../../packages/payload/src/collections/operations/create.ts#L352-L362) is awaited — inside the tx window, which has its own tradeoff; see risk register).
- [ ] Broad `catch` that changes meaning of failures ([jwt.ts#L127](../../../packages/payload/src/auth/strategies/jwt.ts#L127) — acceptable; copy it blindly and it isn't).
- [ ] Mutating a shared object across an `await` boundary — form-state merging exists precisely because of this ([mergeServerFormState.ts](../../../packages/ui/src/forms/Form/mergeServerFormState.ts)).

## Drills

1. **Trace**: write the timeline of two concurrent `initTransaction(req)` calls on the same `req` (microtask-level). Which returns `true`? Prove it from L13-L32.
2. **Predict-then-run**: in a scratch file, reimplement the lifted-resolve pattern around a fake `transaction(cb)` API; make `commit()` and `rollback()` work from outside. Compare with [beginTransaction.ts](../../../packages/drizzle/src/transactions/beginTransaction.ts).
3. **Hunt**: find one more sequential-await loop in [packages/payload/src](../../../packages/payload/src) and decide: shared resource or accidental? (Hint: hooks run sequentially by *contract* — order matters: [create.ts#L197-L209](../../../packages/payload/src/collections/operations/create.ts#L197-L209).)

Self-grade — Basic: you can define microtask vs macrotask. Solid: you can explain why the dataloader is sequential and what `shouldCommit` protects. Strong: you can reproduce the deferred-transaction pattern from memory and name its failure mode (connection dies before callback → must reject the outer waiter).

## Interview angle

1. *"Explain the event loop"* → answer with the transaction-ownership story, not the textbook diagram. Cross-link: [08-interview-prep/01-js-ts-node-deep-dive.md](../08-interview-prep/01-js-ts-node-deep-dive.md) Q1–Q4.
2. *"Promise.all vs sequential awaits?"* → "parallel unless a shared resource forbids it" + dataloader citation (Q5).
3. *"How do you bridge a callback-style API to imperative control?"* → deferred pattern + drizzle citation (Q6).
4. *"How should a web framework handle errors?"* → typed errors + single mapping boundary + centralized rollback (Q7).
