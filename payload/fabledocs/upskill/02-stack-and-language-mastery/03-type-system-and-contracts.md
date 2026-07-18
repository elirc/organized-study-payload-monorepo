# Type System & Contracts — TypeScript as the API

## Mental model

TypeScript's leverage is highest at **boundaries**: if the types at a boundary are precise, whole bug classes can't compile. Payload pushes this hard — your CMS config *generates* the types your queries return, so `payload.find({ collection: 'posts' })` is typed as `Post[]` without hand-written interfaces.

## Where this repo uses it well

### 1. Generated types as a contract

Each test suite has a generated `payload-types.ts` (e.g. [test/_community/payload-types.ts](../../../test/_community/payload-types.ts)); root [payload-types.ts](../../../payload-types.ts) for the dev app. Generation: `pnpm run dev:generate-types <suite>` (**inferred**). Generic plumbing that connects a slug string to its doc type:

- `DataFromCollectionSlug<TSlug>`, `RequiredDataFromCollectionSlug<TSlug>` ([collections/config/types.ts](../../../packages/payload/src/collections/config/types.ts))
- Operation signatures like [create.ts#L64-L69](../../../packages/payload/src/collections/operations/create.ts#L64-L69): `createOperation<TSlug, TSelect>(...): Promise<TransformCollectionWithSelect<TSlug, TSelect>>` — the **select projection is reflected in the return type**: pass `select: { title: true }` and the result type narrows.

Transferable: this is the same idea as Prisma's generated client and tRPC's inference — *derive types from one source of truth instead of writing them twice*. Interview phrase: "single source of truth with codegen at the boundary."

### 2. Discriminated unions everywhere

`Field` is a big discriminated union on `type` ([fields/config/types.ts](../../../packages/payload/src/fields/config/types.ts)): `{ type: 'text', ... } | { type: 'relationship', relationTo, ... } | ...`. Every field walker switches on `field.type` and TS narrows the payload. Access results are `boolean | Where` ([executeAccess.ts#L16](../../../packages/payload/src/auth/executeAccess.ts#L16)) — narrowed by the `hasWhereAccessResult` type guard used in [combineQueries.ts#L15](../../../packages/payload/src/database/combineQueries.ts#L15).

### 3. Type tests as CI citizens

The repo runs **tstyche** type tests (`pnpm run test:types`, config [tstyche.config.json](../../../tstyche.config.json)) — assertions that types *themselves* behave (e.g., select projections narrow correctly). When your types are the product, type regressions are product regressions.

### 4. Repo conventions with type rationale

From [CLAUDE.md](../../../CLAUDE.md): object params over positional (backwards-compatible evolution — adding an optional key isn't a breaking change; adding a positional param is); `import type` separated from value imports (erasable, keeps runtime graphs clean for RSC); types over interfaces (unions/mapped types compose).

## Sharp edges in this repo

- **Non-null assertions**: operations use `args.overrideAccess!`, `locale!` liberally (e.g. [create.ts#L91, L371-L381](../../../packages/payload/src/collections/operations/create.ts#L368-L382)). The invariant "sanitized config populated these" lives in developers' heads, not the types. When you see `!`, ask: where is this guaranteed, and would `MarkRequired` (used in [initTransaction.ts#L10](../../../packages/payload/src/utilities/initTransaction.ts#L10)) express it better?
- **`JsonObject` escape hatches**: deep field data is dynamically shaped; walkers work on `JsonObject` and re-type at the edges. Boundary typing is precise, interior typing is loose — a deliberate tradeoff you should be able to defend *and* criticize.
- **`as` casts at adapter seams**: e.g. [saveVersion.ts#L156-L159](../../../packages/payload/src/versions/saveVersion.ts#L156-L159) (`(result as any).version`). Adapter results are trusted; a wrong adapter breaks at runtime, not compile time.

## unknown vs any, in this codebase's terms

`any` disables checking and **spreads** (one `any` poisons everything it touches); `unknown` forces a narrowing step. The `catch (err)` blocks here treat errors as untyped and immediately route them through helpers ([routeError.ts](../../../packages/payload/src/utilities/routeError.ts)); the logger contract (`{ err, msg }`) keeps error objects structured.

## Drills

1. In a suite with generated types, write `payload.find({ collection: 'posts', select: { title: true } })` and hover the result. Find the mapped type that removed the other keys (follow `TransformCollectionWithSelect`).
2. Write a type guard `isWhereResult(r: boolean | Where): r is Where` and compare with `hasWhereAccessResult` ([packages/payload/src/auth](../../../packages/payload/src/auth)).
3. Find one `!` in [find.ts](../../../packages/payload/src/collections/operations/find.ts) that could actually be undefined at runtime under a malformed call. Would the failure be loud or silent?

Self-grade — Basic: you can read the generics in create's signature. Solid: you can explain slug→type inference and write the type guard. Strong: you can critique the `!` pattern and propose `MarkRequired`/branded types with migration cost in mind.

## Interview angle

1. *"How do you keep API types in sync with the database?"* → codegen from one source of truth; cite generated `payload-types.ts`. → [08-interview-prep/01-js-ts-node-deep-dive.md](../08-interview-prep/01-js-ts-node-deep-dive.md) Q8–Q10.
2. *"Explain discriminated unions"* → `Field` union + walker narrowing (Q9).
3. *"`unknown` vs `any`?"* → spreading-poison framing with the catch-block example (Q10).
4. *"When are non-null assertions acceptable?"* → invariant-held-elsewhere framing; sanitized-config example; better alternatives (Q11).
