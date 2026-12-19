# Bead: dev-q.3.1.6.1 — Fix sase-core capture\_field\_count, LSP single-visit parity, and deletion freshness

[Bead Pages](../README.md) / [dev-q.3.1.6](dev-q.3.1.6.md) / dev-q.3.1.6.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.land.md) · **Assignee:** `dev-q.3.1.6.1` · **Size:** small
**Created:** 2026-12-19 00:42:55 EST
**Plan:** [202612/sase\_cutover\_land\_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover_land_fixes.md)

## Description

core-fixes: fix snipstop_bridge.rs composed capture_field_count and SNIPSTOP_WIRE_SCHEMA_VERSION, add single-visit repeated-stop normalization with numeric-repeat bracing and braced_tabstop_span boundary check in lsp_convert.rs while keeping snipstop-core pinned at 021c9fcc, replace catalog_cache.rs mtime-only freshness with a deletion-safe stat snapshot, and pass sase tool run check.

## Dependencies

- **Blocks:** [dev-q.3.1.6.2](dev-q.3.1.6.2.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.6.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.6.1/README.md) | [dev-q.3.1.6.1](dev-q.3.1.6.1.md) | 0 |
