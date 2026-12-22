# Bead: dev-1n — sase-bob: tests/test\_macro\_workflow.py reads the real ~/.config/sase and fails on an enforcing host

[Bead Pages](../README.md) / dev-1n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md) · **Size:** small
**Created:** 2026-12-22 00:12:41 EST

## Description

Proposed by dev-z.6.1.10 (PROPOSED FOLLOW-UP #4), reproduced and triaged by the dev-z.6.1 land agent. Not caused by that epic. This is test isolation, not a defect in the `#bob` macro.

In sase-bob, `tests/test_macro_workflow.py` reads the real user config. `tests/conftest.py` redirects `SASE_HOME` and `BOB_DIR`, but leaves `HOME` and `XDG_CONFIG_HOME` alone, so `~/.config/sase` still applies. On a host where `bob_sase` dispatch enforcement is on (athena), six cases take the claim path and fail with `already_bound`, `agent_not_live` or `KeyError: 'recorded'`:

- `test_bind_expand_and_record_a_return`
- `test_the_pasted_link_form_binds_the_same_task`
- `test_finally_marks_a_failed_run`
- `test_an_unbound_run_skips_the_post_steps`
- `test_a_missing_bob_never_blocks_the_launch`
- `test_a_hostile_snapshot_stays_quoted`

All 12 cases in the file pass with an empty home: `HOME=<empty dir> XDG_CONFIG_HOME=<empty dir>/c .venv/bin/python -m pytest tests/test_macro_workflow.py`. The macro's Python steps run in a child interpreter, so the redirect has to reach the environment and not only an in-process patch.

Fix: point `HOME` and `XDG_CONFIG_HOME` at throwaway directories in the shared fixture that already redirects `SASE_HOME`, then check that no other test relied on the real home. CI does not show this because its runners have no user config.

---

\## CI failure

- **Node:** `tests/test_macro_workflow.py::test_bind_expand_and_record_a_return`

The same six cases fail on every run on a host with dispatch enforcement on, and all twelve pass every time with an empty HOME and XDG_CONFIG_HOME.

## Lineage

```mermaid
flowchart TD
    n0["dev-1n: sase-bob: tests/test_macro_workflow.py reads the real ~/.config/sase and fails on an enforcing host [open]"]
```
