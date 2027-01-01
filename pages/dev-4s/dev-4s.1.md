# Bead: dev-4s.1 — Bead followers: every agent in a swarm hears you, one agent answers

[Bead Pages](../README.md) / [dev-4s](README.md) / dev-4s.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.land`
**Created:** 2026-12-30 23:09:53 EST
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

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.land/README.md) | [dev-4s.1](dev-4s.1.md) | 0 |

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
