# Bead: beads-i — Memory: agents must never end a turn by assigning Bryan work; only gates may involve him

[Bead Pages](../README.md) / beads-i

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Created by:** [bbugyi200.athena.1n1.f1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1n1.f1/README.md) · **Size:** small
**Created:** 2026-12-15 12:36:28 EST

## Description

Bryan's request on 2026-12-15 (prompt to agent 1n1.f1): 'This last agent just assigned me work... Agents should not be assigning me work. I often don't even read what they have to say unless a gate is involved.' The predecessor 1n1--code ended its turn with an 'To unblock:' list telling Bryan to resume the beads-1.1 gate and relaunch the v2 coder. Memory edits were not requested explicitly, so this is filed as a memory task for triage rather than edited directly.

---

\## Memory update

- **Path:** `user_handoffs.md`

Add a short **core** rule to the global (home/chezmoi) SASE memory so that every project's agents see it. It could be a new note, for example `user_handoffs.md`, or a line in an existing always-loaded note if one fits better. Proposed text:

> Never end a turn by assigning Bryan work: no "relaunch X", no "resume this gate", no "run this command". He often does not read agent reports unless a gate is involved, and he may be away for days or weeks. When work must continue later, arrange the continuation yourself: a monitor or gate follow-up, a `%wait` launch, or another self-continuing mechanism. When a human decision is truly needed, ask through a gate (`/sase_gate`, `/sase_questions`, or a LaunchApproval from `/sase_run`). A gate is the only acceptable way to hand Bryan anything.

Source: Bryan, 2026-12-15, after the v2 rename coder (1n1--code) ended by telling him to resume a gate and relaunch the coder. His words: "Agents should not be assigning me work. I often don't even read what they have to say unless a gate is involved."

## Lineage

```mermaid
flowchart TD
    n0["beads-i: Memory: agents must never end a turn by assigning Bryan work; only gates may involve him [ready]"]
```
