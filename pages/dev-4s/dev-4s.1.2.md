# Bead: dev-4s.1.2 — Tell the owner apart from other readers (sase-core, sase)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.2` · **Size:** medium
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 01:10:48 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

roles: give each change record an owner or follower role, and make the existing read check answer for the owner only.

## Notes

[2026-12-31T06:10:48Z · dev-4s.1.2] Added optional session roles and order-independent owner precedence in sase-core. SASE's bead_readers includes both roles, while bead_followers filters both agents and started_with to owners for existing plugins. Both sase tool run check gates passed (core ecef91a6ae83d6969f2cdac87d685a72, sase bea974cf2886627061f7c3697200b939), as did 158 bead-change tests, 17 tests against the published core, and real sase-bob note_reads_in_store with a rebuilt core, idle/read/started-with followers, a legacy owner and a takeover. No epic symbols. For dev-4s.1.3, run just ratchet-core-revision after this phase's core commit lands and before the first role writes. The two external repos finalize after this turn, so the pin available here (3f08dc0f) predates the new wire field. Omit role for ordinary reads and send it explicitly for assignment or promotion.

## Dependencies

- **Blocks:** [dev-4s.1.3](dev-4s.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.2/README.md) | [dev-4s.1.2](dev-4s.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4s.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4s.1.3][2] | What landed | 1 |
| read-by | [agent:dev-4s.1.4][3] | See notes | 2 |
| read-by | [agent:dev-4s.1.6][4] | Check sibling state before the core change | 1 |
| read-by | [agent:dev-4s.1.7][5] | Sibling state and notes for the contribute phase | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.3/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.4/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.6/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md

<!-- sase:referenced-by:end -->
