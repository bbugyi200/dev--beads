# Bead: dev-q.3.1.6.1 — Fix sase-core capture\_field\_count, LSP single-visit parity, and deletion freshness

[Bead Pages](../README.md) / [dev-q.3.1.6](dev-q.3.1.6.md) / dev-q.3.1.6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.land.md) · **Assignee:** `dev-q.3.1.6.1` · **Size:** small
**Created:** 2026-12-19 00:42:55 EST · **Closed:** 2026-12-19 01:12:26 EST
**Plan:** [202612/sase\_cutover\_land\_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover_land_fixes.md)

## Description

core-fixes: fix snipstop_bridge.rs composed capture_field_count and SNIPSTOP_WIRE_SCHEMA_VERSION, add single-visit repeated-stop normalization with numeric-repeat bracing and braced_tabstop_span boundary check in lsp_convert.rs while keeping snipstop-core pinned at 021c9fcc, replace catalog_cache.rs mtime-only freshness with a deletion-safe stat snapshot, and pass sase tool run check.

## Notes

[2026-12-19T06:12:26Z · dev-q.3.1.6.1--esc_27dae182] Verified the composed capture metadata and wire schema fix already landed in sase-core 833d043e06f61fdc4b2b94d073356eed0adacd54. Added a two-field composed capture regression, single-visit LSP conversion including numeric repeat bracing and escaped defaults, the multi-digit suggest boundary fix, and deletion-safe stat checks for resolved global and project files. Verified immediate removal of Snipstop entries on deletion, overlay creation and removal, and same-size same-mtime replacement on Unix. snipstop-core remains pinned at 021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5. just fmt, git diff --check and sase tool run check passed in sase-core (ToolRun 29ddd0c2a56fabd9df7cd0b4c7b62c31, exit 0, 8147 Rust tests passed, 7 ignored, 140 script tests passed, 0 failures). No epic-symbol entries. The host has no origin/main:Justfile and the core justfile has no epic-symbol rows.

## Dependencies

- **Blocks:** [dev-q.3.1.6.2](dev-q.3.1.6.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.6.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.1.md) | [dev-q.3.1.6.1](dev-q.3.1.6.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.1][1] | Need the phase scope, notes, and design file | 1 |
| read-by | [agent:dev-q.3.1.6.1--esc_27dae182][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-q.3.1.6.land--code][2] | Recheck the approved snippet save recovery landing, phase evidence, and rollup dependencies before closeout | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.1.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
