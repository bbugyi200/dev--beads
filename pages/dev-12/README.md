# Bead: dev-12 — sase-core: sase\_gateway federation\_worker IPC tests fail with SUN\_LEN path-too-long under long TMPDIR

[Bead Pages](../README.md) / dev-12

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1.1.11.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md) · **Size:** small
**Created:** 2026-12-20 00:37:25 EST

## Description

Proposed by dev-z.1.1.11.1 (#1) during dev-z.1.1.11 and reproduced by dev-z.1.1.11.land on sase-core 5e5996f3 (unrelated to dev-z.1.1/dev-z.1.1.11).

In `crates/sase_gateway/src/federation_worker/imp/listener.rs` (`listener_lock_tests`), `crates/sase_gateway/src/federation_worker/imp/tests/ipc.rs`, and `crates/sase_gateway/src/federation_worker/imp/tests/remote.rs`, tests create `tempfile::tempdir()` under ambient `TMPDIR` and bind `tmp.path().join("run").join("worker.sock")`.

When SASE runs an agent with a long `TMPDIR` (e.g. `/home/bryan/.cache/sase/tmp/agent-tmp/<long-session-dir>` >= ~82 bytes), the resulting Unix domain socket path exceeds Linux `SUN_LEN` (108 bytes; macOS is 104 bytes) and all 13 socket-binding tests fail deterministically with:

    InvalidInput: "path must be shorter than SUN_LEN"

With a short `TMPDIR` (e.g. `TMPDIR=/tmp`), all 29 `federation_worker` tests pass.

Fix: allocate the Unix socket tempdir in a short base directory (e.g. `tempfile::tempdir_in("/tmp")` or a shared test helper falling back to `std::env::temp_dir()` when short enough) in the `federation_worker` test fixtures so socket paths never overflow `SUN_LEN` regardless of agent `TMPDIR` length.

---

\## CI failure

- **Node:** `sase_gateway::federation_worker::imp::{listener::listener_lock_tests,tests::ipc,tests::remote} (13 Unix socket tests)`

100% deterministic based on TMPDIR path length: all 13 tests fail with InvalidInput (path must be shorter than SUN_LEN) when TMPDIR is 92 chars (reproduced on 5e5996f3) and all 29 federation_worker tests pass with a short TMPDIR.

## Lineage

```mermaid
flowchart TD
    n0["dev-12: sase-core: sase_gateway federation_worker IPC tests fail with SUN_LEN path-too-long under long TMPDIR [open]"]
```
