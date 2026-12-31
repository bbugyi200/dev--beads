# Bead: dev-4n — sase: the gate copy shelf test can miss the 0.8 second flash on a slow machine

[Bead Pages](../README.md) / dev-4n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 19:16:25 EST

## Description

Found by the dev-48.1 land agent while checking CI. The epic did not cause it.

The test clicks a card, waits until the card counts as copied, and then asserts that the card still has the `-flash` class. The flash is removed by a real 0.8 second timer (`_FLASH_S` in `question_copy_shelf.py`). On a slow machine the timer can fire before the assertion runs.

Fix: make the assertion independent of real time, for example by lengthening `_FLASH_S` in the test or by recording the call to `flash()`.

---

\## Flake report

- **Test:** `tests/ace/tui/test_gate_copy_shelf.py::test_card_and_panel_copies_add_up_and_survive_reopening`
- **Repro:** ``

Failed once in CI on ed03b2f9e3 (Master Gate run 52848666202, shard `test (4)`) at the assertion `_cards(modal)[1].has_class("-flash")`. On the same commit it passed 6 of 6 local runs. The timer explanation comes from reading the code; I did not reproduce the failure locally.

## Lineage

```mermaid
flowchart TD
    n0["dev-4n: sase: the gate copy shelf test can miss the 0.8 second flash on a slow machine [open]"]
```
