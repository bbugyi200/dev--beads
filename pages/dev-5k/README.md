# Bead: dev-5k — sase: delete the old bead\_followers API once released sase-bob stops using it

[Bead Pages](../README.md) / dev-5k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 22:43:00 EST

## Description

sase keeps `bead_followers(bead_id)` (`src/sase/bead/changes/followers.py:156`) only for an installed sase-bob that is older than bead followers. Newer sase-bob reads `bead_readers()`.

Delete it once the **released** sase-bob no longer needs it:

- `bead_followers()` and its `__all__` entry in `src/sase/bead/changes/followers.py`
- its uses in `tests/test_bead/test_bead_changes_launch.py`, `test_bead_changes_followers.py` and `test_bead_changes_following.py`
- the mentions in `docs/contribute/integration-apis.md` (line 275) and `docs/reference/work-units/bead-changes.md` (line 157)
- the fallback in sase-bob, `src/bob_sase/sase_api.py` (near lines 2419 and 2490)

Before deleting it, check that a sase-bob release contains b53d235 and that its minimum sase version has `bead_readers()`.

---

\## Feature proposal

Delete bead_followers(), its tests and docs, and sase-bob's fallback to it.

An installed sase-bob older than bead followers still calls it, so it has to wait for a sase-bob release.

## Lineage

```mermaid
flowchart TD
    n0["dev-5k: sase: delete the old bead_followers API once released sase-bob stops using it [open]"]
```
