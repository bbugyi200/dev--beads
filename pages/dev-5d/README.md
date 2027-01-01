# Bead: dev-5d — sase: test\_a\_cut\_off\_command\_is\_handed\_over\_once\[power-cut\] loses a race for the .git/config lock

[Bead Pages](../README.md) / dev-5d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 20:52:02 EST

## Description

Proposed by dev-4f.1.11 (#2), and seen on its own by dev-4s.1.3 (#2).

The test's harness (`_reboot_harness.py:234`) fails when a `git config --local sase.workspaceGitObjectsSource true` cannot lock `.git/config`, because another write to the same checkout holds it. Two config writes race in the test's primary checkout. Serialize them, or retry the write when the lock is taken.

---

\## Flake report

- **Test:** `tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut]`
- **Repro:** ``

Failed once in ToolRun a1dd3de180b72c66ec3b20ea69159dbf (dev-4f.1.11), then passed 5 of 5 reruns with the change and 3 of 3 on the clean base. Failed once in ToolRun ab1ef13bb79d6626db5b953832f3012c (dev-4s.1.3), then passed 2 of 2 reruns. Same error both times: could not lock config file .git/config: File exists. Both failures were in full parallel check runs.

## Lineage

```mermaid
flowchart TD
    n0["dev-5d: sase: test_a_cut_off_command_is_handed_over_once[power-cut] loses a race for the .git/config lock [open]"]
```
