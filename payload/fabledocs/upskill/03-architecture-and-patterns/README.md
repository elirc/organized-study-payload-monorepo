# 03 — Architecture & Patterns

The judgment module. Module 01 told you *where* things are; this one teaches *whether they're right*, which is exactly what mid-level interviews probe.

| File | Covers |
| --- | --- |
| [01-boundaries-and-layers.md](01-boundaries-and-layers.md) | The four layers, what each owns, where the boundaries leak |
| [02-data-model-and-persistence.md](02-data-model-and-persistence.md) | Adapter contract, config→schema, transactions, migrations |
| [03-validation-auth-and-permissions.md](03-validation-auth-and-permissions.md) | Every validation layer; authn vs authz; the `overrideAccess` foot-gun |
| [04-side-effects-async-and-reliability.md](04-side-effects-async-and-reliability.md) | Hooks, email, jobs, retries, idempotency, what runs inside transactions |
| [05-pattern-catalog.md](05-pattern-catalog.md) | 16 pattern cards — recognition training |
| [06-architecture-critique.md](06-architecture-critique.md) | Strongest choices, real risks, what I'd change owning this — doubles as system-design interview prep |

Vocabulary you'll use throughout (all interview words): **invariant** (a condition that must always hold), **boundary** (where responsibility changes hands), **contract** (a promise between components), **blast radius** (how much breaks when this breaks), **idempotency** (safe to run twice).
