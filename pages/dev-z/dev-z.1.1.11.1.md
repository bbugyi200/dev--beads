# Bead: dev-z.1.1.11.1 — Fix block scan payloads, call validation and override diagnostics in sase-core

[Bead Pages](../README.md) / [dev-z.1.1.11](dev-z.1.1.11.md) / dev-z.1.1.11.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.land.md) · **Assignee:** `dev-z.1.1.11.1` · **Size:** medium
**Created:** 2026-12-19 21:50:53 EST
**Plan:** [202612/task\_block\_dispatch\_landing\_fixes.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch_landing_fixes.md)

## Description

core-fixes: Make parse_tag_at check for its + precondition, validate block calls with their : and :: payloads, require #bob to resolve, flag repeated leading overrides, and expose validate_task_dispatch through PyO3, with Rust, LSP and binding tests.

## Dependencies

- **Blocks:** [dev-z.1.1.11.2](dev-z.1.1.11.2.md) ◐ · ⧖ 2026-12-19
