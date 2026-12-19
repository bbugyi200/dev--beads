# Bead: dev-u — sase: tests/\_conftest\_environment.py (and bead sync git rebase --continue) do not clear GIT\_EDITOR=false in agent shells

[Bead Pages](../README.md) / dev-u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.land.md) · **Size:** small
**Created:** 2026-12-19 08:01:39 EST

## Description

Reported by dev-q.3.1.3 #3 (forwarded via dev-q.3 #3) and independently hit in live `sase bead update` sync during `dev-q.land` (`sync-261219_075926-1607619-630d57bd.log`: `git rebase --continue failed: error: there was a problem with the editor 'false'`). Non-interactive agent shells export `GIT_EDITOR=false`. Because Git prioritizes `GIT_EDITOR` over `-c core.editor=true`, both the 18 test helpers that pass `-c core.editor=true rebase --continue` (e.g., `tests/sdd/test_revision_pin_conflict_resolver.py:323`, `tests/test_rebase_gate_publication.py:351`) and production bead-sync `git rebase --continue` fail deterministically unless `GIT_EDITOR` is unset or overridden to `true`. `tests/_conftest_environment.py` already scrubs ambient agent/terminal variables (`TERM`, `NO_COLOR`, `SASE_*`, `TMUX_PANE`), but still omits `GIT_EDITOR` at `sase@de0713e3a0ea540705b89e9d110f97e21037aade`. Scrub `GIT_EDITOR` (and `GIT_SEQUENCE_EDITOR`) in `tests/_conftest_environment.py`, and set `GIT_EDITOR=true` in managed bead-sync `git rebase --continue` subprocess invocations.

---

\## CI failure

- **Node:** `tests/_conftest_environment.py (18 git rebase --continue tests incl. tests/sdd/test_revision_pin_conflict_resolver.py and tests/test_rebase_gate_publication.py)`

100% deterministic whenever ambient `GIT_EDITOR=false` is exported (all 18 tests fail without unsetting `GIT_EDITOR`, and all 18 pass with `env -u GIT_EDITOR` in dev-q.3.1.3; live `sase bead update` also aborted with `problem with the editor 'false'` after auto-resolving bead conflicts in dev-q.land). Confirmed `GIT_EDITOR` is still absent from `tests/_conftest_environment.py` at de0713e3a0.

## Lineage

```mermaid
flowchart TD
    n0["dev-u: sase: tests/_conftest_environment.py (and bead sync git rebase --continue) do not clear GIT_EDITOR=false in agent shells [open]"]
```
