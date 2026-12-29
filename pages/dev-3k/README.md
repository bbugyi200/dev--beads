# Bead: dev-3k — sase: the ghost text reveal-beat test failed once on a loaded machine

[Bead Pages](../README.md) / dev-3k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 09:14:59 EST

## Description

Proposed by dev-2z.1.1 (PROPOSED FOLLOW-UP #12) and triaged by the dev-2z.1 land agent. The test depends on the timing of the reveal beat, and the machine was loaded.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_next_word_inline_tail.py::test_typing_through_ghost_restarts_reveal_beat`
- **Repro:** ``

It failed once in a full run split into 8 parts on cb5a3708e2 plus the dev-2z.1.1 patch, on a loaded machine. It then passed alone on the same tree. The assertion text was not recorded.

## Lineage

```mermaid
flowchart TD
    n0["dev-3k: sase: the ghost text reveal-beat test failed once on a loaded machine [open]"]
```
