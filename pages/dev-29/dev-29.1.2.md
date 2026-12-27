# Bead: dev-29.1.2 — Render drawers as sections in sase-bob

[Bead Pages](../README.md) / [dev-29.1](dev-29.1.md) / dev-29.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-29.md) · **Assignee:** `dev-29.1.2` · **Size:** medium
**Created:** 2026-12-26 13:35:03 EST · **Closed:** 2026-12-26 15:27:14 EST
**Plan:** [202612/drawer\_sections.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/drawer_sections.md)

## Description

bob-mirror: in sase-bob, render each drawer as a peer of Requirements, read that text back for live updates, mark bob_task as headed, add parts to the mirror command's JSON, and update the docs.

## Notes

[2026-12-26T20:26:56Z · dev-29.1.2] PROPOSED FOLLOW-UP: sase-bob is red on a clean main without this phase — 95 unit tests (51 failed, 44 errors) fail the same way before and after the change, and GitHub CI on main shows the same test_harvest and test_reactions families. Already tracked, so corroborate rather than file anew: dev-15 (the test setup omits the research_swarm provider; installing sase-research-artifacts 0.3.1 from source fixes 82 of the 95, while PyPI 0.2.0 only registers the old sase_xprompts entry point), dev-1m and dev-1n (they cover the areas of the other 13: 7 in tests/test_reactions.py and 6 in tests/test_macro_workflow.py, which fail identically on a pristine export of HEAD).

[2026-12-26T20:27:14Z · dev-29.1.2] Each drawer of a Bob task is now its own section beside Requirements in sase-bob, on beads and in the #bob prompt. asks.py reads those sections back for live updates, bob_task is marked headed, sase bob mirror prints parts[], and the docs match. Verified: sase tool run check exits 1 only on failures the clean tree has too (lint passes; 95 failed or errored before and after, same set; 3156 passed against 3073 before). Drawer-free tasks keep the same text and digest across renderer versions 1 and 2 (39,762 random tasks), and version 1 beads upgrade without a note. Reading back agrees with a second splitter written from the docs on about 32,500 task pairs. The real-sase mirror, live, live_updates, privacy and privacy_timing proofs pass with a local debug bob, source sase and core 0.47.2. Not proven here: bead parts from a real core, because the core-parts phase had not landed; unit tests cover that shape and dev-29.1.4 proves it.

## Dependencies

- **Blocks:** [dev-29.1.4](dev-29.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-29.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.2/README.md) | [dev-29.1.2](dev-29.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-29.1.2][1] | Confirm the phase is still in progress and unchanged before closing | 2 |
| read-by | [agent:dev-29.1.3][2] | Need the notes from the mirror phase | 1 |
| read-by | [agent:dev-29.1.4][3] | Need what the renderer phase landed | 1 |
| read-by | [agent:dev-2c.1.3][4] | How it verified research_swarm tests in sase-bob | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2c.1.3/README.md

<!-- sase:referenced-by:end -->
