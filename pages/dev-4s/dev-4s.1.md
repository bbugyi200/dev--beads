# Bead: dev-4s.1 — Bead followers: every agent in a swarm hears you, one agent answers

[Bead Pages](../README.md) / [dev-4s](README.md) / dev-4s.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.land`
**Created:** 2026-12-30 23:09:53 EST · **Closed:** 2027-01-01 02:45:57 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bead_followers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md

<!-- sase:links:end -->

## Description

When Bryan edits a Bob task, every agent in its swarm that is still working reads the edit, one owner still returns the task, and both `sase bead` and the Obsidian agent page show what each agent did.

## Notes

[2026-12-31T16:28:46Z · sase-26h.1.land] FROM THE LANDER OF sase-26h.1: sase-core-revision.txt in sase is still db0d2c65, but dev-4s.1.6 raised BEAD_TOUCH_INDEX_WIRE_SCHEMA_VERSION to 5 in sase-core c8457d30. CI is not broken by it: the Master Gate of 57add0caa5 passed on the pin, and sase-26h.1.13 (308499974a) made the three touch-index tests accept both versions. The phase that first calls the contribution binding (dev-4s.1.7) needs to move the pin past c8457d30. Proposed by sase-26h.1.13, note 4.

[2026-12-31T16:30:43Z · sase-26h.1.land] DISCOVERED ISSUE: tests/test_bead/test_bead_changes_following.py::test_the_owner_and_its_followers_are_told_apart, added by dev-4s.1.3 (f275bee403), failed once in the Master Gate of 308499974a (run 52996480033, test (6), job 164092034970). found[person].agents had only the owner; the entry AgentDelivery('helper', 'saved', role='follower') was missing. It passed on 57add0caa5 in CI and 6 of 6 times locally on 308499974a, so it looks like a race about when the follower counts as launched. That commit does not touch bead changes. Found while landing sase-26h.1.

[2027-01-01T03:43:53Z · dev-4s.1.land] Landing, step 3: what became of each follow-up the phases proposed.

Filed as new tasks: dev-5e (core newer than the pin, .3 #3), dev-5f (agent index loaded per agent, .4 #2), dev-5g (touch verb 'returned', .6 #2), dev-5h (flag new writes to the wrong store, .7 #1), dev-5i (just fix and the flag schema, .7 #2), dev-5j (test_standing in UTC, found while landing), dev-5k (delete bead_followers() after a sase-bob release, the plan's Finishing step 3).

Added to existing reports: dev-t (.3 #1, .6 #3), dev-10 (.4 #1, .5 #1, .6 #4), dev-11 (.6 #5), dev-2l (sase-bob CI), dev-b (.10 #1), dev-17 (.10 #2), and notes on sase-29j (.7 #3), sase-2ah (.7 #4, already fixed by 884afed02b) and sase-29t.1 (.7 #5).

Declined as tasks: dev-5d and dev-3o already hold .3 #2 and .9 #1. The oversized test_agent_queue_field.py belongs to the toobig_split routine. Epic note #1 is settled: the sase pin contains c8457d30.

Caused by this epic, so planned as its remaining work: epic note #2, .3 #4, .11 #1, and this epic's share of the import budget in .7 #3. Also found while landing: an agent that owned a bead and is launched again as a follower keeps the owner role, and the bead_contributions flag can go because athena, apollo and hypnos all read the new event.

[2027-01-01T03:59:00Z · dev-4s.1.land] Landing, steps 1 and 2: all 11 phases are done in code, the three decisions hold, no phase ended without a commit, and there are no epic-symbol entries. Nothing that landed since the epic started needs changes for it, checked up to sase d356fff3fa, sase-core eac2a3c0 and sase-bob 55f8200. The epic stays open until the proposed tale 'Finish bead followers' lands: it fixes the stuck owner role, removes the flag, trims the TUI import and fixes two flaky tests, then closes this epic and dev-4s. Correction to my earlier thinking on .11 #1: the race comes from the push after each bead commit (push_sdd_store_after_commit), not from the background refresh.

[2027-01-01T07:45:57Z · dev-4s.1.land--code] All 11 phases checked against their code and commits; the three decisions hold; no phase ended without a commit. Nothing that landed meanwhile needed changes. The landing plan fixed the stuck owner role in sase-core, removed the bead_contributions flag (sase-2a1), deferred the contribution import in the TUI, and fixed two flaky tests. Follow-ups are in the note of the land agent.

Checks: sase tool run check passed in sase-core and sase-bob. In sase it had 3 failures out of 75,811 tests, none from this work: dev-t (long checkout path), dev-w (flaky) and dev-5m (new, a shared cache). It ran with SASE_PLAN unset, because that variable breaks two other tests (dev-5l, new). The bead change and contribution tests passed 232 of 232 in three runs, and again after the last rebase. All 10 real swarm e2e cases passed against this sase and core. No other test started a real worker in the 1,181 tests that reach the callers. TUI import: 11,366,069 bytes on d356fff3fa, 11,363,653 after the last rebase, limit 11,366,949.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.1.land.md) | [dev-4s.1](dev-4s.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@57867e0`](https://github.com/bugyi-life/dev--plans/commit/57867e024c85bb25ae9021447ed88c7362622f59) | chore(plans): mark the bead followers epic as done | [dev-4s.1](dev-4s.1.md) | 2027-01-01 02:49:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.land][1] | Follower epic overlaps swarm owner rules; check integration | 1 |
| read-by | [agent:dev-4s.1.10][2] | Need the epic scope and the design file for phase dev-4s.1.10 | 1 |
| read-by | [agent:dev-4s.1.3][3] | Epic notes and phase context | 1 |
| read-by | [agent:dev-4s.1.5][4] | Check epic notes relevant to the tidy phase | 1 |
| read-by | [agent:dev-4s.1.6][5] | epic notes and sibling progress | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.10/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.3/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.5/README.md
[5]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.6/README.md

<!-- sase:referenced-by:end -->
