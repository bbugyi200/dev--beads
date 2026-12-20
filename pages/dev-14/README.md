# Bead: dev-14 — bob-cli: ref\_library::tests::extra\_pass\_and\_additive\_id\_resolution\_agree\_on\_the\_fixture flakes under parallel load

[Bead Pages](../README.md) / dev-14

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.land/README.md) · **Size:** small
**Created:** 2026-12-20 06:00:59 EST

## Description

Proposed by dev-z.2.1.5 #1 during dev-z.2.1 verification in `bob-cli` (verified still present at `bob-cli@050bd1a0b1c3557c890ea722a83b4073fec50dfb`).

In `src/native/ref_library/tests.rs:1140-1156` (`extra_pass_and_additive_id_resolution_agree_on_the_fixture`), the test calls `super::blocked_by::measure_id_resolution` (`src/native/ref_library/blocked_by.rs:450-462`), which times `collect_open_id_carriers_wanted` (`extra_time`) first on a cold pass and `collect_open_id_carriers_all` (`additive_time`) second on a warm pass using live wall-clock `std::time::Instant::now()`, then asserts `extra_time <= additive_time * 20`. Under heavy parallel `cargo test --lib` contention (`RUST_TEST_THREADS=16`), OS thread scheduling jitter on the tiny fixture vault can cause `extra_time` to exceed `20 * additive_time` even though the resolution logic is healthy and `extra_n <= additive_n` holds.

Remove the flaky live wall-clock ratio assertion from the unit test (keeping the deterministic count/agreement invariants, or moving timing checks to a dedicated benchmark/microbench harness).

---

\## Flake report

- **Test:** `src/native/ref_library/tests.rs::extra_pass_and_additive_id_resolution_agree_on_the_fixture`
- **Repro:** `cargo test --locked --lib (parallel under RUST_TEST_THREADS=16 in bob-cli)`

Observed by dev-z.2.1.5 #1 during parallel full `cargo test --lib` runs on bob-cli (failed in parallel suite, passed 1/1 in isolation on the unchanged tree; failure set varied run to run). Confirmed unchanged at `bob-cli@050bd1a0b1c3557c890ea722a83b4073fec50dfb` in `src/native/ref_library/tests.rs:1151-1155` (`assert!(extra_time <= additive_time * 20, ...)`) and `src/native/ref_library/blocked_by.rs:450-462`.

## Lineage

```mermaid
flowchart TD
    n0["dev-14: bob-cli: ref_library::tests::extra_pass_and_additive_id_resolution_agree_on_the_fixture flakes under parallel load [open]"]
```
