# Bead: dev-2r — sase: monitor show and list hang for minutes because they reconcile every project's full history

[Bead Pages](../README.md) / dev-2r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-2c.1.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-2c.1.land.md) · **Size:** medium
**Created:** 2026-12-27 09:03:13 EST

## Description

Found while closing dev-2c.1 on athena, 2026-12-27.

`sase monitor show <id>` and `sase monitor list` print nothing for minutes. Interrupting
both gives the same stack: `list_monitors` -> `_monitor_records` -> `project_records`
(src/sase/monitor/store.py) -> `query_agent_artifact_index`, waiting in the Rust query.

Likely root cause: `project_records` sets `include_full_history=agent_session is None`. Its
docstring says that a lane read skips the full-history source reconciliation, so a call
without a session walks the project's whole history. `resolve_ref` in
src/sase/main/monitor/common.py calls `list_monitors(project=None)`, so showing one monitor
does that for every project, even when the full id is given.

Measured on athena (index 461 MB, load average about 14 to 24): the same query with
`agent_session` set took 0.05 s for 1 record. Without it, `show` had not finished after
120 s and `list` had not finished after 45 s. How long an idle machine takes was not
measured.

Possible fix: resolve a monitor id from the index without the source reconciliation, and
let `list` read the index the same way unless `--all` needs more.

---

\## Bug

- **Location:** `src/sase/monitor/store.py project_records; src/sase/main/monitor/common.py resolve_ref`

On athena, run: timeout 120 sase monitor show <any finished monitor id>. It prints nothing and exits 124. Then time project_records(project, only_monitors=True, agent_session=<session>): about 0.05 s.

Agents and people cannot read a monitor's retained output, and each try can cost an agent its whole command limit.

## Lineage

```mermaid
flowchart TD
    n0["dev-2r: sase: monitor show and list hang for minutes because they reconcile every project's full history [open]"]
```
