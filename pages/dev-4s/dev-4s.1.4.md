# Bead: dev-4s.1.4 — Show followers in sase bead (sase)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.4` · **Size:** medium
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 10:21:18 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

show: the FOLLOWERS section and followers[] JSON, with results hidden from agents that must stay independent.

## Notes

[2026-12-31T15:21:08Z · dev-4s.1.4] PROPOSED FOLLOW-UP: sase's Symvision lint fails with 9 false errors in a checkout that has no sase/repos/linked/sase-bob — the Justfile passes only that path, so a sase checkout opened from another project reports sase-bob pragmas as unused (run d431b2d42e23e2385ae3c878bd67f5b9, labeled UNKNOWN). Passes with SYMVISION_EXTERNAL_REPO_PATHS set to a sase-bob checkout. Consider opening the clone in _setup, or naming the missing clone in the error.

[2026-12-31T15:21:13Z · dev-4s.1.4] PROPOSED FOLLOW-UP: wait.results loads the whole artifact index once per agent, about 0.2 s each — build_wait_results in sase src/sase/axe/run_agent_wait_results.py could use the single batched query that run_results now makes.

[2026-12-31T15:21:18Z · dev-4s.1.4] sase bead show and read now list a bead's followers below RETURN, and JSON has followers[]; sase.bead.followers.load_followers(issue, viewer) feeds both. A follower that is still working sees every member's name and state, but only the results of agents it waits for, directly or not; its read opens with who returns the bead. Beads without followers print as before. Verified: full sase tool run check passed (3523c768ab97231f4d0f292486f7861a) with SYMVISION_EXTERNAL_REPO_PATHS pointing at a sase-bob checkout, which this checkout lacked. 16 new tests cover the five requested snapshots (running, finished, failed, missed note, working researcher), retries, takeover and unreadable records. Also rendered the real sase-29t and dev-4s swarms with stand-in change records; loading 7 followers takes about 0.3 s once warm. Choices for later phases: JSON also has reason (why a member failed); a commit to the repo that holds a listed report is left out of refs; a member that ended without reading a change gets its own line, 'Finished without reading'; summary stays null until contribute records one, so finished rows say (no summary). Docs updated: bead-cli-inspection, bead-changes, integration-apis. No epic symbols.

## Dependencies

- **Depends on:** [dev-4s.1.3](dev-4s.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4s.1.5](dev-4s.1.5.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4s.1.7](dev-4s.1.7.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.4](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.4/README.md) | [dev-4s.1.4](dev-4s.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4s.1.4][1] | Check for changes before closing | 2 |
| read-by | [agent:dev-4s.1.7][2] | Sibling state and notes for the contribute phase | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.4/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md

<!-- sase:referenced-by:end -->
