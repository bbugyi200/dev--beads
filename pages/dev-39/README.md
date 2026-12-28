# Bead: dev-39 — sase: a leased workspace stays broken for good once a remote-tracking ref loses its commit

[Bead Pages](../README.md) / dev-39

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-38](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-38/README.md) · **Size:** medium
**Created:** 2026-12-28 18:14:28 EST

## Description

A leased workspace borrows git objects from the primary clone (`objects/info/alternates`). When the
primary is deleted and cloned again, commits that only the old clone held are gone. Any remote-tracking
ref in the workspace that points at one makes every `git fetch` there fail with `fatal: bad object`.

What keeps it broken:

- `_fetch_origin_with_retries` in `src/sase/workspace_provider/_lease_git.py` runs
  `git fetch --quiet origin` and raises at once, because the error is not retryable. It never prunes.
- `acquire_operational_lease` in `lease.py` tries up to three slots when materialization fails, but
  preparation runs after that loop. The next lease takes the same lowest free slot and fails again.
- `sase workspace repair -p <project> -n` prints "Registry is in sync with the filesystem."
- The new primary has no `gc.pruneExpire=never` or `sase.*` marker. `ensure_sase_alternate_for_reuse`
  does not set them again, so the borrowed objects are unprotected.

Seen on the Mac for bob-cli: 650 external_issue_mirror runs failed this way from 2026-12-03 to
2026-12-28, and every sase-bob dispatch for that project failed too. On a copy of the workspace's
git directory, `git remote prune origin` removed the dead refs and the next fetch succeeded.

Possible fix: on `bad object refs/remotes/...`, prune (or delete the refs whose objects are missing) and
retry the fetch once; let `workspace repair` find such refs; protect a re-cloned primary again on reuse.

---

\## Bug

- **Location:** `src/sase/workspace_provider/_lease_git.py (_fetch_origin_with_retries), lease.py (acquire_operational_lease)`

In a workspace that shares objects with its primary, keep a remote-tracking ref whose commit only the primary holds and whose branch is deleted on origin. Delete the primary, clone it again, then take an operational lease: git fetch fails with 'bad object' every time.

Every leased job for that project on that machine fails until someone prunes the refs by hand.

## Lineage

```mermaid
flowchart TD
    n0["dev-39: sase: a leased workspace stays broken for good once a remote-tracking ref loses its commit [open]"]
```
