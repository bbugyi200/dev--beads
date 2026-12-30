# Bead: dev-47 — bob-cli: gap\_notes\_scan\_only\_canonical\_daily\_notes\_and\_dedupe\_copies flakes across clock ticks

[Bead Pages](../README.md) / dev-47

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-45--code](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-45.md) · **Size:** small
**Created:** 2026-12-30 02:02:14 EST

## Description

In bob-cli (src/native/log_history/tests.rs:811-824), gap_notes_scan_only_canonical_daily_notes_and_dedupe_copies calls load(vault.path(), None) twice (cold load then cached load) without pinning a reference timestamp. When wall-clock time advances between the two calls, the recency decay score differs slightly and assert_eq!(cached.phrases_for(LogKind::Gap), gap) fails. Pass a fixed timestamp or set BOB_NOW in TestEnvGuard so both loads compute scores against the same reference clock.

---

\## Flake report

- **Test:** `native::log_history::tests::gap_notes_scan_only_canonical_daily_notes_and_dedupe_copies`
- **Repro:** `cargo test --lib -- gap_notes_scan_only_canonical_daily_notes_and_dedupe_copies`

Failed once in parallel full cargo test --lib (11704 passed, 1 failed) at 2026-12-30T07:00Z with score 0.017376130593683634 vs 0.01737615050807324 at src/native/log_history/tests.rs:823. Passed immediately on serial rerun in 0.01s on the exact same tree. Root cause: lines 811 and 822 call load(vault.path(), None) without pinning now (or BOB_NOW), so crossing a clock tick between the uncached load and cached reload shifts the recency decay score and fails assert_eq!(cached.phrases_for(LogKind::Gap), gap).

## Lineage

```mermaid
flowchart TD
    n0["dev-47: bob-cli: gap_notes_scan_only_canonical_daily_notes_and_dedupe_copies flakes across clock ticks [open]"]
```
