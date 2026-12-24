# Bead: dev-28 — bob-cli: the first Keep sync after the cache reset hits Google's per-minute limit and saves no progress

[Bead Pages](../README.md) / dev-28

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-26](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-26/README.md) · **Size:** medium
**Created:** 2026-12-24 09:54:10 EST

## Description

Repository: bobs-org/bob-cli (`+bob-cli`).

`ada0801c9` (bob-cli-15g.1.1) stamps the Keep state cache with `_STATE_GENERATION = 2` and drops any older cache, so the first sync after the update downloads the whole Keep account again. That download gets no protection from Google's limit of 150 sync requests per minute per user.

What happened on athena on 2026-12-24 (EST):

- 09:39:44: `gkeep.sync: on` reached athena. The cache there was from 22 December, had no generation stamp, and held 10,429 nodes.
- 09:40:02: the cron `bob gkeep sync -q` started the full download.
- 09:40:14: `bob gkeep sync -d` was run by hand and started a second full download. A dry run takes no locks.
- Both ended with HTTP 429 (`SyncsPerMinutePerProjectPerUser`, limit 150). The cron run took 50 s.
- `state.json` was not replaced, so the next try starts from nothing.

Root causes in the code:

1. `connect()` calls `save_state` only after `authenticate(..., sync=True)` has fetched every page, so a 429 throws away all progress.
2. The 429 retry waits 2 s and then 4 s. The quota window is one minute, so the retry cannot outlast it.
3. A dry run takes no lock, so it can run a second full download beside the cron one.
4. Two runs that fail together count as two failures, which doubled the backoff from about 1 h to about 2 h (next try moved from 10:35 to 11:43).

Not known: whether one full download alone stays under 150 requests a minute. If it does not, `sync` can never recover by itself. Measure the page count with a fake or with Bryan's help; agents must not run it against live Keep.

Suggested fix: on a 429 during a full download, wait for the next quota window within the adapter timeout, or save finished pages and resume; keep a second full download from starting while one runs, dry runs included. Update "Known limits" and "Shared notes" in `docs/gkeep.md`. The same first download is still ahead on apollo (old cache, no stamp) and probably on the Mac, and the quota is per user, so machines share it.

---

\## Bug

- **Location:** `scripts/gkeep_adapter.py: connect(), load_state(), bounded_send(); src/native/gkeep/sync.rs: sync()`

With a Keep cache that has no bob_state_generation stamp and a large account, start `bob gkeep sync -q` and, within seconds, `bob gkeep sync -d`. Both fail with HTTP 429 and state.json is not replaced. Seen once on athena, 2026-12-24 09:40 EST; not reproduced since, because that needs live Keep.

`bob gkeep sync` hands no Keep notes to agents until a full download gets through. Each failed try lengthens the wait, up to 6 hours.

## Lineage

```mermaid
flowchart TD
    n0["dev-28: bob-cli: the first Keep sync after the cache reset hits Google's per-minute limit and saves no progress [open]"]
```
