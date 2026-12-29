# Bead: dev-3j — sase: the Statistics pane responsiveness test misses its 16 ms limit on a loaded machine

[Bead Pages](../README.md) / dev-3j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 09:14:52 EST

## Description

Proposed by dev-2z.1.1 (PROPOSED FOLLOW-UP #6) and triaged by the dev-2z.1 land agent. The timed loop presses the group key 20 times and requires a 95th percentile below 16 ms. It already uses SchedulerAdjustedClock, so waiting for a CPU does not explain the miss by itself.

---

\## Flake report

- **Test:** `tests/ace/tui/test_statistics_pane_loading.py::test_auto_refresh_soak_keeps_event_loop_and_message_pump_responsive`
- **Repro:** ``

Line 174: the group 95th percentile was 16.94 ms against 16 ms in full check 32d520ef5342c8a56103f154df77144c. It passed on the same patch in focused check dd33534b76e6796ef49ed9d590165d41, and on clean eeb8468b9c in 4bbf8f05ca7ddc6847053aad01c52b03. Seen once.

## Lineage

```mermaid
flowchart TD
    n0["dev-3j: sase: the Statistics pane responsiveness test misses its 16 ms limit on a loaded machine [open]"]
```
