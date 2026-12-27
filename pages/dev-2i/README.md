# Bead: dev-2i — sase: make the pruned prompt repaint test independent of the next layout tick

[Bead Pages](../README.md) / dev-2i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 23:19:43 EST

## Description

At sase 667e4b5f02 tests/ace/tui/widgets/test_prompt_input_bar_detach.py:55 expects a stale compositor entry after awaiting bar.remove(). A layout tick can already have dropped it. Make the stale map condition deterministic and still exercise the full repaint of a pruned PromptTextArea. The socket issue dev-12 is unrelated.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_input_bar_detach.py::test_pruned_prompt_text_area_survives_full_repaint`
- **Repro:** `sase tool run check in sase with the detach test selected`

dev-29.1.3 check a473c79b529a63389546079354eb6590 failed once on gw1, with only the screen in visible_widgets, then passed in isolation on the unchanged tree. One failure in seven days of local signatures, total runs unknown.

## Lineage

```mermaid
flowchart TD
    n0["dev-2i: sase: make the pruned prompt repaint test independent of the next layout tick [open]"]
```
