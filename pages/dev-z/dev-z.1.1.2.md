# Bead: dev-z.1.1.2 — Validate and retain task\_dispatch in Rust

[Bead Pages](../README.md) / [dev-z.1.1](dev-z.1.1.md) / dev-z.1.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.2` · **Size:** medium
**Created:** 2026-12-19 16:01:28 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

## Description

dispatch-schema: Validate task_dispatch against macro inputs, expose its schema to editor consumers and retain the contract through Rust catalog loading and resolution.

## Notes

[2026-12-19T21:32:53Z · dev-z.1.1.2] PROPOSED FOLLOW-UP: Stabilize the sase-core query-cache timing test under load — check 25df30fe91ebfe7f03dfcebf3293d257 failed only agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode (query_cache.rs:238, 143.62 ms cold vs 180.34 ms warm). It passed twice unchanged in isolation including on the same binary (60.22 ms vs 8.21 ms). A clean git archive of b8e25f7b reproduced the exact assertion with just test -p sase_core --lib agent_scan:: (415 passed, 1 failed, 1 ignored, 229.10 ms cold vs 235.70 ms warm despite 40 vs 0 decodes). No matching task found in the project store.

## Dependencies

- **Blocks:** [dev-z.1.1.3](dev-z.1.1.3.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.2/README.md) | [dev-z.1.1.2](dev-z.1.1.2.md) | 0 |
