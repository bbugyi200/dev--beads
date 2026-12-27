# Bead: dev-29.1.4 — Prove the sections end to end against real sase and bob

[Bead Pages](../README.md) / [dev-29.1](dev-29.1.md) / dev-29.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-29.md) · **Assignee:** `dev-29.1.4` · **Size:** small
**Created:** 2026-12-26 13:35:03 EST · **Closed:** 2026-12-26 23:09:16 EST
**Plan:** [202612/drawer\_sections.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/drawer_sections.md)

## Description

proof: in sase-bob, test that sase-core splits every rendered task exactly as the renderer built it, extend the real-sase end-to-end proofs with drawers, and check the result on real tasks read-only.

## Notes

[2026-12-27T04:08:52Z · dev-29.1.4] PROPOSED FOLLOW-UP: corroborate dev-1m and dev-1n — the same 13 sase-bob unit tests (7 in tests/test_reactions.py, 6 in tests/test_macro_workflow.py) still fail on a clean main 5a97f65 and on ddc4beb, with source sase 73f7344c09 and core 127297fd. dev-15 also still holds: the test setup needs sase-research-artifacts 0.3.1 installed from source by hand.

[2026-12-27T04:08:58Z · dev-29.1.4] PROPOSED FOLLOW-UP: let the sase-bob source setup take a prebuilt core wheel — `just install-venv` with SASE_RUST_CORE_PATH always compiles sase-core in release mode, and on apollo that waited over 60 minutes in the host compile queue without finishing. The sase Justfile already accepts SASE_CORE_WHEEL, and the sase Master Gate uploads a sase-core-wheel artifact built from the pinned core commit, which is what this phase installed instead.

[2026-12-27T04:09:16Z · dev-29.1.4] sase-core splits every rendered Bob task exactly as the sase-bob renderer built it. New tests/test_section_split.py compares the parts for the whole drawer table, the fence cases and 6000 seeded tasks. Scratch fuzzing of about 330,000 harder tasks found no core mismatch. DEFECT FOUND AND FIXED in sase-bob: asks.py always took the longest fence, so prose that starts with an odd backtick run above a code block was misread in about 1.5% of the hard tasks; it now follows the core rule (0 of about 193,000 misread), and docs/bob-contracts.md says so. Real sase: a task with loose notes, a Notes drawer, The Goal and a title the old regex misses shows the same sections in sase bob mirror, bead read text, JSON parts and the bead page; an edit inside a drawer during a run gives one update that reads + Note in “The Goal”. Passed through just e2e: mirror, live (both cases), privacy, privacy_timing, live_updates, linked_tasks. Not run: the other e2e files. Real tasks, read-only: Bob knows 4 open tasks with a block ID and drawers; for 3 the preview was compared with the note (every drawer has its section, in order, with its rows), and for all 4 the core split equals the mirror parts. The vault was not changed. sase tool run check 9873b04c248e317fc6eefcd3d19c4a15 exits 1: lint passes, 3367 passed, 13 failed, the same 13 as on the clean tree (dev-1m, dev-1n). Built with source sase 73f7344c09, a debug bob from source, and the CI wheel of core 127297fd, because the local release build waited over an hour in the compile queue.

## Dependencies

- **Depends on:** [dev-29.1.2](dev-29.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [dev-29.1.3](dev-29.1.3.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-29.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.4/README.md) | [dev-29.1.4](dev-29.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-29.1.3][1] | See status of the sibling proof phase | 1 |
| read-by | [agent:dev-29.1.4][2] | Confirm the phase is unchanged before closing | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.4/README.md

<!-- sase:referenced-by:end -->
