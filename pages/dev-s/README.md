# Bead: dev-s — sase-core: bead::seal\_watch::tests::probe\_measures\_a\_small\_store\_as\_ok flakes under heavy parallel load

[Bead Pages](../README.md) / dev-s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.land.md) · **Size:** small
**Created:** 2026-12-19 07:59:08 EST

## Description

Reported by dev-q.3.1.2 #1 (forwarded via dev-q.3 #1). In sase-core (verified still present at 00d5085a817f212a4514cfe5a1cde541a33d7fc4), `crates/sase_core/src/bead/seal_watch.rs:301` (`probe_measures_a_small_store_as_ok`) asserts `assert!(!report.warn)` against a live wall-clock 50ms sweep-warn threshold (`bead_seal_watch_triggers`). Under heavy parallel `sase tool run check` host load (load1 ~37), filesystem sweeping a 3-stream tempdir can exceed 50ms and fail the test even though the store triggers are healthy. Decouple the wall-clock sweep threshold from the small-store assertion or test threshold logic with injected/synthetic timing.

---

\## Flake report

- **Test:** `crates/sase_core/src/bead/seal_watch.rs::probe_measures_a_small_store_as_ok`
- **Repro:** `cargo test -p sase_core bead::seal_watch::tests::probe_measures_a_small_store_as_ok (under parallel sase tool run check load)`

Failed once during full parallel `sase tool run check` in dev-q.3.1.2 (6691 passed, 1 failed) at load1 ~37 when live sweep duration exceeded the 50ms warn threshold; passed immediately in isolation in 0.16s on the unchanged tree. Wall-clock `assert!(!report.warn)` at seal_watch.rs:309 confirmed unchanged at sase-core@00d5085a81.

## Lineage

```mermaid
flowchart TD
    n0["dev-s: sase-core: bead::seal_watch::tests::probe_measures_a_small_store_as_ok flakes under heavy parallel load [open]"]
```
