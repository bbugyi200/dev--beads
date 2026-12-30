# Bead: dev-3m.1.3 — Put the takeover rule in sase-core

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.3` · **Size:** small
**Created:** 2026-12-29 10:25:31 EST · **Closed:** 2026-12-29 12:38:41 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

rule: In sase-core, add a pure function and its Python binding that turn a bead's status and stranded-work verdict into take over, ordinary claim, or a refusal with a reason code. No sase change here. See "Phase rule" in the epic plan.

## Notes

[2026-12-29T17:38:41Z · dev-3m.1.3--1] Implemented pure seven-step bead takeover rule in crates/sase_core/src/bead_takeover/ (24 unit tests) and bead_takeover_evaluate PyO3 binding in crates/sase_core_py/src/stranded_work/ (3 tests); verified full sase-core check gate (just check, ToolRun 8542b852be92607fb4aa94eca451f27f, monitor 5v9s9dkw7w82) passed with exit 0 and no --epic-symbol entries.

## Dependencies

- **Blocks:** [dev-3m.1.5](dev-3m.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.1.3.md) | [dev-3m.1.3](dev-3m.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.3--1][1] | Verify phase scope, decisions, and current state before closing dev-3m.1.3 | 1 |
| read-by | [agent:dev-3m.1.4][2] | Sibling phase results | 2 |
| read-by | [agent:dev-3m.1.5][3] | Sibling phase results and interfaces for the takeover phase | 1 |
| read-by | [agent:dev-3m.1.6][4] | Sibling phase results and interfaces for coder_bind | 1 |
| read-by | [agent:dev-3m.1.8][5] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.1.3.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.4/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.5/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.6/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
