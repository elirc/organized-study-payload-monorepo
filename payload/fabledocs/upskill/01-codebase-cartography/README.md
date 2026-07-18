# 01 — Codebase Cartography

Before you can modify a system safely you must be able to say where things live, who owns what, and how a request moves through it. This module builds that map for the Payload monorepo.

| File | What it gives you |
| --- | --- |
| [01-system-map.md](01-system-map.md) | Monorepo shape, package ownership, public vs private surfaces |
| [02-file-reading-order.md](02-file-reading-order.md) | 30 files in reading order, split junior/mid/senior |
| [03-domain-glossary.md](03-domain-glossary.md) | Collection, global, field, hook, access, draft… with code locations |
| [04-runtime-and-tooling-map.md](04-runtime-and-tooling-map.md) | pnpm/Turbo, dev server, test runners, runtime boundaries |
| [05-key-flows.md](05-key-flows.md) | Seven end-to-end traces — the backbone of the whole curriculum |

Interview relevance: "walk me through a codebase you know well" is a standard mid-level screen question. This module *is* the answer; rehearse [01-system-map.md](01-system-map.md) aloud.
