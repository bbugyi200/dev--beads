# Bead: dev-z.6.1.8 — Retire both tags in Task Card and deploy the updated plugins

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.8` · **Size:** medium
**Created:** 2026-12-21 07:31:52 EST · **Closed:** 2026-12-21 13:53:37 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

obsidian-tags: Confirm the committed config is applied, update bob-ledger-tools and bob-navigation-hotkeys including cached catalogs and fixtures, and sync.

## Notes

[2026-12-21T18:53:27Z · dev-z.6.1.8] PROPOSED FOLLOW-UP: bob-plugins docs-check lint budget fails on clean tree too (docs/reference/plugins/bob-navigation-hotkeys.md 6026 words vs 6000 cap); needs a docs-budget fix outside this phase

[2026-12-21T18:53:37Z · dev-z.6.1.8] Retired #agent_plan/#agent_research from Task Card surfaces and deployed both bundles. Applied committed chezmoi config (chezmoi update -a --force); new bob binary lists agent/off/on/hide with zero warnings. Updated 018 twin to 4-entry catalog with canonical bob-cli vectors copied byte-for-byte, regenerated fallback config/report (3 reserved tags) from the new binary, filtered retired rows in 279c decode+restore and 317 stage Rows, and kept Delegate legacy-strip arming plus plan/research merge, Tags g, and violet capsule. Verified: npm build, build:check, docs-inventory:check, full unit (13272 pass/0 fail), perf (55 pass), delegate e2e incl legacy-tag replacement, sase e2e, both bundles synced without -F with backups, second dry run clean for both, deployed-vault smoke confirms new catalog. docs-check lint budget fails identically on clean tree; recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Blocks:** [dev-z.6.1.10](dev-z.6.1.10.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-z.6.1.7](dev-z.6.1.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md) | [dev-z.6.1.8](dev-z.6.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.6.1.10][1] | Need epic decisions and predecessor evidence for the round-trip phase | 1 |
| read-by | [agent:dev-z.6.1.8][2] | Need full details including notes | 2 |
| read-by | [agent:dev-z.6.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][4] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
