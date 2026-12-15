# Bead: beads-6 — sase: install-venv in agent-opened sase checkouts builds a stale sase\_core\_rs

[Bead Pages](../README.md) / beads-6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** large
**Created:** 2026-12-15 09:17:27 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md

<!-- sase:links:end -->

## Description

Proposed by beads-2.1 (PROPOSED FOLLOW-UP #1), triaged by the beads-2 land agent.

\## Observation

In a sase checkout opened from another project (for example
`sase repo open sase` from the dev project, giving `<workspace>/sase/repos/external/projects/sase`),
`just install-venv` leaves `sase_core_rs` 0.44.2. That build lacks newer bindings
(`bead_zombie_plan_tree_snapshot`, `project_local_commands`). So 13 scoped tests fail
the same way on a clean base:

- test_cli_close_gate_settle (4)
- test_snooze_close_regression (3)
- test_cli_close_note (1)
- test_check_sase_core_rs_bindings_tool (1)
- test_cli_work_cleanup_confirm (2)
- test_cli_zombies (2)

\## Independent corroboration (beads-2 land, 2026-12-15)

The beads-2 land audit ran sase tests with a borrowed venv
(`~/projects/github/sase-org/sase/.venv`). 6 tests failed on the stale `sase_core_rs`
wheel: `bead_open()` arity, and a missing `unscanned_wire_schema_version`. Unrelated
code changes then look like regressions.

\## Likely root cause (to confirm)

The install path does not build `sase_core_rs` from the sase-core revision pinned in
`sase-core-revision.txt` when no sibling sase-core checkout exists. It falls back to an
older published wheel.

---

\## Bug

- **Location:** `sase just install-venv / sase_core_rs build in external checkouts (sase repo open sase)`

sase repo open sase; just install-venv; run test_cli_close_gate_settle, test_snooze_close_regression, test_cli_zombies -> 13 fail on clean base with missing bindings

Every agent verifying sase from another project sees false failures and cannot trust just check

## Lineage

```mermaid
flowchart TD
    n0["beads-6: sase: install-venv in agent-opened sase checkouts builds a stale sase_core_rs [ready]"]
```
