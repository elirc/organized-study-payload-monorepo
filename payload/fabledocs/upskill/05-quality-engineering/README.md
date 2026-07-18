# 05 — Quality Engineering

How this repo keeps a 40-package monorepo shippable: layered tests over bootable mini-configs, database-matrix integration runs, Playwright e2e, type tests, and perf suites. Then the transferable disciplines: systematic debugging, measure-first performance, security checklists, and "how would I know this broke?"

| File | Covers |
| --- | --- |
| [01-testing-strategy.md](01-testing-strategy.md) | The layers, what belongs where, flake prevention |
| [02-writing-tests-here.md](02-writing-tests-here.md) | Seven concrete test recipes with commands |
| [03-systematic-debugging.md](03-systematic-debugging.md) | The method + five repo-specific scenarios |
| [04-performance-thinking.md](04-performance-thinking.md) | Hotspot map with anchors; how to find N+1s, slow renders |
| [05-security-checklist.md](05-security-checklist.md) | Threat-by-threat map to real code + pre-merge checklist |
| [06-observability-and-operations.md](06-observability-and-operations.md) | Logging, health, migrations-as-deploys, "how would I know?" |
