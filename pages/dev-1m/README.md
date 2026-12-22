# Bead: dev-1m — sase-bob: 8 unit tests still assert the pre-dev-1j hold reason and ledger schema 11

[Bead Pages](../README.md) / dev-1m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md) · **Size:** small
**Created:** 2026-12-22 00:12:34 EST

## Description

Proposed by dev-z.6.1.10 (PROPOSED FOLLOW-UP #3), reproduced and triaged by the dev-z.6.1 land agent. Not caused by that epic.

Eight sase-bob unit tests assert values that sase-bob 9d6a293 (dev-1j, "keep holds honest and recover revoked grants") changed on purpose. That commit updated `test_grant_harvest.py`, `test_handoff.py`, `test_launch_gate.py` and `test_ledger.py`, but not these two files:

- `tests/test_reactions.py`: seven `test_redo_*` cases.
  - `test_redo_holds_when_the_live_recipe_drifts_after_reservation[edit|remove|add]` (line 1309), `test_redo_recovered_bead_must_carry_the_reserved_recipe[text|digest]` (line 1381) and `test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered` (line 1401) expect the hold reason `changed`. `intake.CHANGED` is now `task changed`.
  - `test_redo_rechecks_route_before_retrying_failed_draft` (line 902) expects `destination not dispatchable` and now gets `store visibility unknown`.
- `tests/test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null` (line 103) pins `SCHEMA_VERSION == 11`. The ledger schema is now 12.

Reproduce in a source-backed venv: `.venv/bin/python -m pytest tests/test_reactions.py tests/test_mirror_tooling.py`.

Fix the tests. Use the exported constants instead of literals where that keeps the assertion meaningful. For the route case, first confirm that `store visibility unknown` is the reason dev-1j intended when the store cannot be resolved, because that one is a different reason and not a rename. Keep the v11 migration test about the v11 step, not the latest version.

This keeps sase-bob CI red alongside the missing research provider tracked in dev-15.

---

\## CI failure

- **Node:** `tests/test_reactions.py::test_redo_holds_when_the_live_recipe_drifts_after_reservation[edit]`

The same eight nodes fail on every run at 4061216, locally and in CI run 50960988882, on fixed string and schema-version comparisons. They passed at 12cbd17, before 9d6a293.

## Lineage

```mermaid
flowchart TD
    n0["dev-1m: sase-bob: 8 unit tests still assert the pre-dev-1j hold reason and ledger schema 11 [open]"]
```
