# Bead: dev-2g — Refresh Apollo’s stale Rust stable toolchain for sase-core checks

[Bead Pages](../README.md) / dev-2g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 23:19:27 EST

## Description

On Apollo rust-toolchain.toml requests stable and CI installs a current stable, but rustc +stable --version still says 1.95.0 (2026-04-14) here. The two lint sites predate dev-29.1.1 (b9f33b02 and 5e5996f3). Phase 1 checked Clippy successfully with the installed 1.100.0. CI 52006940531 passed for 4f919d85. Bring the host-managed stable channel and its rustfmt and clippy components up to date using the appropriate host maintenance workflow, then check an unchanged sase-core checkout. Preserve the project lint policy.

---

\## Bug

- **Location:** `Apollo rustup stable and sase-org/sase-core rust-toolchain.toml`

Check rustc +stable --version and run sase tool run check in sase-core. On 1.95.0, nonminimal_bool at crates/sase_core/src/agent_scan/index/lookup_recovery.rs:310 and overly_complex_bool_expr at crates/sase_core/src/editor/sase_block/analyze_tests.rs:495 stop the check.

Clean local gates cannot reach the workspace tests.

## Lineage

```mermaid
flowchart TD
    n0["dev-2g: Refresh Apollo’s stale Rust stable toolchain for sase-core checks [open]"]
```
