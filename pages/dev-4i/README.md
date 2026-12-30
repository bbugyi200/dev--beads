# Bead: dev-4i — sase-bob: a bead that one tick cannot find loses its automatic launch and asks for approval

[Bead Pages](../README.md) / dev-4i

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4h](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4h/README.md) · **Size:** medium
**Created:** 2026-12-30 15:57:29 EST · **Closed:** 2026-12-30 18:42:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:dev-4g][1] | The launch that lost its automatic approval |
| related | [bead:dev-4h][2] | The question that found this bug |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4g/README.md
[2]: https://github.com/bugyi-life/dev--beads/blob/main/pages/dev-4h/README.md

<!-- sase:links:end -->

## Description

An approved Bob launch loses its automatic approval, and asks for a person, when one tick
cannot find its bead. The bead itself did not change.

Root cause, two parts in `sase-bob` at `b56aa12`:

1. **Adopting a draft does not publish it.** `Drafter._draft` calls `beads.confirm_run`,
   which pushes the store, only when the adopted bead has `works_on` (a `#for` task). Every
   other adopted bead is recorded from its local commit, so other clones cannot see it.
2. **A missing bead counts as a changed bead.** `LaunchDesk.recheck` returns `BEAD_CHANGED`
   when `beads.bead()` is `None`. That is not a transient hold, so harvest revokes the grant.
   Core never renews a revoked grant for the same request, so `_recover_revoked_grants` sets
   `gate_only` and stages a manual gate. Core treats the same case as `BeadUnknown`, a hold
   that it checks again.

Suggested fix:

- Publish on every adoption: call `confirm_run` whether or not `works_on` is set.
- In `recheck`, when the bead is missing, read again from a refreshed store
  (`bead(..., fresh=True)`). If it is still missing, keep the grant and wait, as for a store
  that cannot be read. Core already holds such a grant as `bead unavailable`. Keep the
  revoke for a bead that was found and differs.
- Keep a limit, so a deleted bead still reaches a person.
- Tests: a lane killed between commit and push, then adoption and an automatic launch; one
  missed read that keeps the grant; a real change that still revokes it.

---

\## Bug

- **Location:** `sase-bob: src/bob_sase/draft.py Drafter._draft (adoption) and src/bob_sase/launch_gate.py LaunchDesk.recheck`

In the `tests/test_grant_harvest.py` harness: claim, approve, `gates_stage()`; make
`h.beads.bead` return `None` for one `h.harvest()`; restore it; `gates_stage()`. The request
goes `claimed` -> `held (bead changed)` with the grant revoked -> `gated` with `gate_only`.
Raising `SaseApiError` instead of returning `None` keeps the grant.

Seen on athena on 2026-12-30: a SASE update restarted the routines while the lane was
publishing dev-4g. Its push log `sync-261230_153136-2800003-5c29bb5b` has no `completed`
event. GitHub first got the commit (967a727) at 15:33:43, inside the next push. The tick that
ended at 15:33:12 revoked the grant.


3 of the 169 approved launches since 2026-12-19 needed a manual approval this way (sase-24w, sase-24x, dev-4g). dev-4g waited about 7 minutes for a person.

## Lineage

```mermaid
flowchart TD
    n0["dev-4i: sase-bob: a bead that one tick cannot find loses its automatic launch and asks for approval [closed]"]
```

## Runs

- [dev-4j](../dev-4j/README.md) ✓ done · 2026-12-30

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4h][1] | Check whether the timed-out link writes landed | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4h/README.md

<!-- sase:referenced-by:end -->
