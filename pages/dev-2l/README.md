# Bead: dev-2l — sase-bob: isolate the handoff replay test from the system bob executable

[Bead Pages](../README.md) / dev-2l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 23:20:45 EST

## Description

In tests/test_handoff.py:153 the fixture uses a fake ledger, but gate_command calls answer_gate with a real BobClient. LaunchDesk.answer first calls _load_note_states and returns failed instead of refused if bob list_agents is unavailable. Provide a deterministic fake for this dependency in the test. Exercise both launch and drop replay assertions without relying on a host install and preserve fail-closed behavior for missing card state. This is distinct from the provider missing in dev-15.

---

\## CI failure

- **Node:** `tests/test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse`

On efe2bbc this passes with bob available and fails with PATH=$PWD/.venv/bin:/usr/bin:/bin, with both normal and isolated HOME. Expected refusal that authority moved, got card state unavailable. The same case fails in GitHub runs 51998432953 (pre-epic), 52004203961 and 52050565634.

## Lineage

```mermaid
flowchart TD
    n0["dev-2l: sase-bob: isolate the handoff replay test from the system bob executable [open]"]
```
