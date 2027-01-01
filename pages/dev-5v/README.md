# Bead: dev-5v — sase: published pages never show a standing task's runs or how they ended

[Bead Pages](../README.md) / dev-5v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-5u](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-5u/README.md) · **Size:** medium
**Created:** 2027-01-01 11:37:41 EST

## Description

A standing task's published page never lists its runs, and every run's page keeps saying `open` after the run has ended.

Cause: pages of existing beads are refreshed only by `publish_committed_bead_pages` (`src/sase/bead_pages/publication.py`), which skips a commit without a `SASE_BEAD` tag. The agents of a run get only the launch bead and never an assignment, so their commits carry no tag. Recording and settling a run (`publish()` in `src/sase/axe/standing_store.py`) goes through the shared bead write, which only seeds missing pages (`seed_missing_bead_pages`).

Possible fix: refresh the run's lineage when a run is recorded and when it is settled. `docs/reference/work-units/bead-pages.md` says that refreshing a run's lineage also refreshes the page of the bead it works on, and `render_runs` already renders the `## Runs` section. Runs that exist today need one `sase bead pages refresh --write`.

---

\## Bug

- **Location:** `src/sase/axe/standing_store.py (publish), src/sase/bead_pages/publication.py`

On 2027-01-01, in an up-to-date checkout of sase-org/sase--beads, all 9 pages with task type `run` said `open`, though 8 of those runs were closed. `pages/sase-29x/README.md` was last written when the run was created (2026-12-31 09:21), and the run closed at 14:06 that day. `pages/sase-29k/README.md` was last written on 2026-12-30 and has no `## Runs` section, while `sase bead show sase-29k` lists 9 runs.


Anyone who follows a run's PAGE link sees an open run without a result, and the standing task's page has no history.

## Lineage

```mermaid
flowchart TD
    n0["dev-5v: sase: published pages never show a standing task's runs or how they ended [open]"]
```
