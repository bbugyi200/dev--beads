# Bead: dev-3i — sase-bob: measure whether agents open the research reports shown on Bob beads

[Bead Pages](../README.md) / dev-3i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.land/README.md) · **Size:** medium
**Created:** 2026-12-29 09:14:28 EST

## Description

Planned in dev-2z.1 (plan:202612/bob_task_report_links.md, Landing step 2). Wait 30 days so that there is enough use to measure.

Bob beads now name linked research reports: rows in Linked Tasks, and words in the Bob Task text. Measure whether agents open them.

1. Collect the reports that beads show: `report in <project> · research:<path>` in the `linked_tasks` or `bob_task` field.
2. Collect the audited reads of those reports by those beads' own agents from `artifact_reads.jsonl`. Reads of another project's report carry `target_project`.
3. Compare them.

**If agents opened fewer than one in four, remove the rows and the words from sase-bob and keep the reader** (`sase artifact read -p`). Consider `research:<project>@<path>` references or stored links only if reports from other projects turn out to be common.

---

\## Feature proposal

Compare the reports shown on Bob beads with the audited reads by those beads' agents, and remove the rows and words if fewer than one in four were opened.

It needs about 30 days of real use after the rollout, so the epic cannot do it.

## Lineage

```mermaid
flowchart TD
    n0["dev-3i: sase-bob: measure whether agents open the research reports shown on Bob beads [open]"]
```
