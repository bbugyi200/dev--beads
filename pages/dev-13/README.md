# Bead: dev-13 — sase-core: telemetry::timeout\_tests::tool\_run\_show\_releases\_gil\_while\_waiting flakes under parallel GIL contention

[Bead Pages](../README.md) / dev-13

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1.1.11.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md) · **Size:** small
**Created:** 2026-12-20 00:45:46 EST

## Description

Observed by dev-z.1.1.11.land on sase-core 5e5996f3ee4eb693b7df196f9cb694add4d758d4 (unrelated to dev-z.1.1/dev-z.1.1.11).

In `crates/sase_core_py/src/telemetry/timeout_tests.rs:144`, `tool_run_show_releases_gil_while_waiting` asserts `gil_wait < Duration::from_millis(100)` on `Python::with_gil(|_py| {})`. Because all 503 `sase_core_py` tests run in parallel threads sharing a single Python GIL inside one process, sibling tests holding the GIL under load can delay acquisition past 100 ms even though `py_tool_run_show` properly releases the GIL.

Fix: serialize GIL-timing tests or use a deterministic signal / load-tolerant bound (or a longer busy timeout vs threshold gap) so concurrent `sase_core_py` test threads cannot trip the 100 ms wall-clock assertion.

---

\## Flake report

- **Test:** `crates/sase_core_py/src/telemetry/timeout_tests.rs::tool_run_show_releases_gil_while_waiting`
- **Repro:** `TMPDIR=/tmp sase tool run check (in sase-core)`

1/2 runs failed under heavy parallel host load: run a7a42044c3ef14afc59057430f8d95ac failed with 'tool_run_show must release the GIL while waiting, gil_wait=135.942823ms' (502 passed, 1 failed); immediate rerun 940e520542dc8a177d1fd2366eca5fb2 on the unchanged tree succeeded (exit 0).

## Lineage

```mermaid
flowchart TD
    n0["dev-13: sase-core: telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting flakes under parallel GIL contention [open]"]
```
