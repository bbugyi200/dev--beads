# Bead: dev-62 — sase: stats project says confirmed without checking the plan stores

[Bead Pages](../README.md) / dev-62

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.land/README.md) · **Size:** medium
**Created:** 2027-01-01 12:50:38 EST

## Description

Planned as a follow-up in plan:202612/bob_daily_numbers.md and checked by the dev-4y.1 land agent on athena with sase d88eac3e81.

`sase stats project -r DAY -j` sets `/freshness/status` to `confirmed` after it checks only the code repositories (`src/sase/stats/project/refresh.py`). Plan stores are never compared with origin, and even a plan store it cannot read does not change the status. A stale or missing plan store therefore gives a low `plans_committed` total that still says `confirmed`.

Bob trusts that status: `bob nightly` saves the total in the day's note as Plans. Recounting the last 2 days limits the damage but does not remove it. No wrong number is known today. The one unreadable store, sase-bob's, does not exist on GitHub, and the other projects add up to the total (9 + 10 + 22 = 41 on December 30).

Check plan stores against origin as the code repositories are, and add a status for them that a caller can require. Treat a store that was never created as having no plans, or `confirmed` would never be reached.

---

\## Bug

- **Location:** `src/sase/stats/project/refresh.py`

On athena, run sase stats project -r 2026-12-30 -j. /freshness/status is confirmed, while /data/issues lists repo_unavailable for the plans repo of gh_bobs-org__sase-bob and that project's plans_committed is null.

A low plan count would be saved in a daily note as if it were complete.

## Lineage

```mermaid
flowchart TD
    n0["dev-62: sase: stats project says confirmed without checking the plan stores [open]"]
```
