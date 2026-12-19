# Bead: dev-w — sase: test\_auto\_refresh\_merge\_live\_hints\_and\_warmup\_release\_obsolete\_payloads flakes under scoped just check

[Bead Pages](../README.md) / dev-w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.land.md) · **Size:** large
**Created:** 2026-12-19 08:02:20 EST

## Description

Reported by dev-q.3.1.4 #3 (forwarded via dev-q.3 #5). `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads` failed intermittently during scoped `just check` (`sase tool run check 2c2cf88bf781208acbb589f06eaba39c`), then passed immediately when run in isolation on both the dirty tree and clean `sase@6e096579ad`. Confirmed test still present at `sase@de0713e3a0:448`. Root cause of the async refresh/warmup timing race has not yet been diagnosed (sized `large` per SASE size guidance).

---

\## Flake report

- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- **Repro:** `pytest tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads (failed under parallel scoped just check, passed serially)`

Failed during scoped `just check` run `2c2cf88bf781208acbb589f06eaba39c` in dev-q.3.1.4; passed isolated on both the dirty tree and clean `sase@6e096579ad`. Test remains unchanged at `sase@de0713e3a0:448`.

## Lineage

```mermaid
flowchart TD
    n0["dev-w: sase: test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads flakes under scoped just check [open]"]
```
