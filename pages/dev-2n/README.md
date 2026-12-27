# Bead: dev-2n — sase: two repo opens at the same time can drop one repo from the run's record

[Bead Pages](../README.md) / dev-2n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-2c.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-2c.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 07:33:50 EST

## Description

Proposed by dev-2c.1.6 (note 5) and confirmed in source by the dev-2c.1 land agent at sase aca22bcc4a. Root cause: record_opened_repo reads opened_linked_workspaces.json, captures a Git baseline (slow), then writes the whole file back, with no lock. Two opens that overlap both start from the same records, and the later write drops the other repo. Fix: lock the read-modify-write per artifacts directory, or re-read right before the write under that lock. merge_opened_repo_records has the same shape. Add a test with two overlapping opens.

---

\## Bug

- **Location:** `src/sase/_linked_repo_markers.py: record_opened_repo`

Run 'sase repo open bob-cli -r x' and 'sase repo open gh:bobs-org/bob-plugins -r x' at the same time in one agent run. Seen at 22:14:51 EST on 2026-12-26: 'sase repo log' lists both, but the run's opened_linked_workspaces.json kept only bob-cli.

'sase final context' lists no obligation for the lost repo, so an agent's changes there are never committed. Opening the repo again repairs it.

## Lineage

```mermaid
flowchart TD
    n0["dev-2n: sase: two repo opens at the same time can drop one repo from the run's record [open]"]
```
