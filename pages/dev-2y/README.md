# Bead: dev-2y — sase-bob #for redo tests miss redo\_claimed and held counts

[Bead Pages](../README.md) / dev-2y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2v--code](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2v.md) · **Size:** small
**Created:** 2026-12-27 20:31:38 EST

## Description

Reproduce with .venv/bin/pytest -q tests/test_attach.py in bobs-org/sase-bob. Investigate why run_reactions returns no redo_claimed at line 159 and no held at lines 177 and 219. Cover test_redo_reads_the_live_block_and_follows_the_whole_chain, test_redo_holds_for_a_different_close_then_retries_after_reopen and test_a_fresh_tag_on_the_same_anchor_starts_a_new_chain. Keep the named target and supersession rules intact. Check command run 6c89d20672357d5b7695657b7576ebee used source SASE 0.19.0, sase-core-rs 0.47.4 and the research provider. Verify against the intended dependency versions.

---

\## CI failure

- **Node:** `tests/test_attach.py::test_redo_reads_the_live_block_and_follows_the_whole_chain`

The same three KeyErrors occurred twice on unmodified 9359263 with a clean test home, both for the file alone and with the reaction and macro workflow tests. The working tree reproduced all three.

## Lineage

```mermaid
flowchart TD
    n0["dev-2y: sase-bob #for redo tests miss redo_claimed and held counts [open]"]
```
