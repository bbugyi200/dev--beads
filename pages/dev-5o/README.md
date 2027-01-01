# Bead: dev-5o — sase: the bead attachment drawing test fails on Python 3.12 because it breaks every Path.stat

[Bead Pages](../README.md) / dev-5o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-50.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-50.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 04:21:07 EST

## Description

`tests/ace/tui/widgets/test_agent_display_bead_attachments.py::test_numbering_and_drawing_never_touch_the_files`
fails in the sase Master Gate since the test landed in addadc7c9 (sase-2ab).

Root cause: the test replaces `pathlib.Path.stat` with a function that raises, for every
path. Drawing the lane also looks up the project's display name. That lookup goes through
`sase_home()` and `state_write_guard._resolve_path`, which calls
`Path.resolve(strict=False)`. On Python 3.12, which CI uses, `resolve` calls
`self.stat()` and hits the replacement. On Python 3.14 it does not, so the test passes on
athena, also when it runs alone.

Fix the test, not the product: let only the attachment's own path fail, or replace the
function that the attachment code uses to look for the file.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_display_bead_attachments.py::test_numbering_and_drawing_never_touch_the_files`

It failed in both Master Gate runs since it landed, 53109405464 (addadc7c9) and 53116745286 (d83d32f3b), each time with the same traceback through pathlib.resolve on Python 3.12. It passes on Python 3.14 with the same tree.

## Lineage

```mermaid
flowchart TD
    n0["dev-5o: sase: the bead attachment drawing test fails on Python 3.12 because it breaks every Path.stat [open]"]
```
