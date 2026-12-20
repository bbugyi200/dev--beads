# Bead: dev-z.1.1.2 — Validate and retain task\_dispatch in Rust

[Bead Pages](../README.md) / [dev-z.1.1](dev-z.1.1.md) / dev-z.1.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.2` · **Size:** medium
**Created:** 2026-12-19 16:01:28 EST · **Closed:** 2026-12-19 16:54:51 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

## Description

dispatch-schema: Validate task_dispatch against macro inputs, expose its schema to editor consumers and retain the contract through Rust catalog loading and resolution.

## Notes

[2026-12-19T21:32:53Z · dev-z.1.1.2] PROPOSED FOLLOW-UP: Stabilize the sase-core query-cache timing test under load — check 25df30fe91ebfe7f03dfcebf3293d257 failed only agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode (query_cache.rs:238, 143.62 ms cold vs 180.34 ms warm). It passed twice unchanged in isolation including on the same binary (60.22 ms vs 8.21 ms). A clean git archive of b8e25f7b reproduced the exact assertion with just test -p sase_core --lib agent_scan:: (415 passed, 1 failed, 1 ignored, 229.10 ms cold vs 235.70 ms warm despite 40 vs 0 decodes). No matching task found in the project store.

[2026-12-19T21:54:51Z · dev-z.1.1.2] Implemented macro_catalog::TaskDispatchWire and validate_task_dispatch against MacroInputHint, ranged frontmatter errors and hover, and optional task_dispatch on catalog and assist entries with the winning tags and inputs. All 7 focused tests passed. Both sase tool run check attempts passed formatting, features and Clippy and failed only the unrelated query_cache timing assertion (6,768 passed, 5 ignored). Reproduced on clean b8e25f7b and recorded in proposed follow-up #1. Separate binding, gateway, LSP, core integration and script suites passed. No phase epic symbols found.

## Dependencies

- **Blocks:** [dev-z.1.1.3](dev-z.1.1.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.2/README.md) | [dev-z.1.1.2](dev-z.1.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.11.land][1] | Review parent epic dev-z.1.1 descendants before resumed landing | 1 |
| read-by | [agent:dev-z.1.1.2][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.2/README.md

<!-- sase:referenced-by:end -->
