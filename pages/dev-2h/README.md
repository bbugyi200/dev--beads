# Bead: dev-2h — sase: stop comparing process duration to admission wait in the child-once test

[Bead Pages](../README.md) / dev-2h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 23:19:35 EST

## Description

At sase 667e4b5f02 the child marker, exit status and state pass. tests/tool/_admission_settlement.py:105 assumes spawn duration must be less than admission wait, which a busy runner cannot promise. Use controlled times or recorded boundaries to check that the wait is excluded while retaining the exactly-once assertion. This is separate from dev-12, which covers Rust gateway Unix socket lengths.

---

\## Flake report

- **Test:** `tests/tool/test_admission.py::test_admitted_run_executes_its_child_once`
- **Repro:** `sase tool run check in sase with the admission test selected`

dev-29.1.3 check a473c79b529a63389546079354eb6590 failed once on gw3 comparing duration_ms to wait_ms after a 0.3 s holder timer. It passed on immediate isolated rerun on the unchanged tree. Four machine-local failures in seven days, total runs unknown.

## Lineage

```mermaid
flowchart TD
    n0["dev-2h: sase: stop comparing process duration to admission wait in the child-once test [open]"]
```
