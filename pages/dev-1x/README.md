# Bead: dev-1x — bob-plugins: today-links test "a pane that opens before the vault write takes the edit itself" flakes under load

[Bead Pages](../README.md) / dev-1x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1u--2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-1u.md) · **Size:** small
**Created:** 2026-12-23 19:58:49 EST

## Description

\## Flake report

- **Test:** `scripts/test-task-status-cycler-today-links.cjs::a_pane_that_opens_before_the_vault_write_takes_the_edit_itself`
- **Repro:** `seq 36 | xargs -P 12 -I{} node --test scripts/test-task-status-cycler-today-links.cjs`

Fail/pass on clean bob-plugins upstream (194bc0bb), 36 runs of the file each way:
serial 0 failed, 12 in parallel 9 failed. An earlier 60-run parallel batch failed 16.
It also failed two full `npm run test:unit` runs on a busy machine and passed the later ones.
It is always this one test of the file's 24.

Cause: the fixture's `harness.app.vault.process` wrapper echoes each write into open panes
from `setTimeout(..., 5)`, even when the write changed nothing. In this test the pane opens
during `process`, so the plugin edits the editor and leaves the saved note alone. When
`press()` takes longer than 5 ms, the timer then puts the unchanged saved text back into the
editor before `assert.equal(editor.getValue(), RETIRED)`. The plugin itself is fine.

Fix: echo only when the write changed the saved text, or drive the echo from a mocked timer.
Then check with the parallel command below.

Found while verifying dev-1u, which does not touch task-status-cycler or this test.

## Lineage

```mermaid
flowchart TD
    n0["dev-1x: bob-plugins: today-links test \"a pane that opens before the vault write takes the edit itself\" flakes under load [open]"]
```
