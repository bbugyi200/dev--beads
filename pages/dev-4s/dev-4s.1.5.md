# Bead: dev-4s.1.5 — Shorten what sase bead prints about readers (sase)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.5` · **Size:** small
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 13:51:42 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

tidy: one line per note instead of one per agent, one reply sentence per edit, and no swarm members in REFERENCED BY.

## Notes

[2026-12-31T18:51:35Z · dev-4s.1.5] PROPOSED FOLLOW-UP: sase check fails symvision in a sase checkout opened from +dev — the Justfile reads sase/repos/linked/sase-bob, but `sase repo open sase-bob` puts it in external/projects/sase-bob, so sase-bob URI pragmas report missing symbols; passing --external-repo-path at the opened checkout is clean

[2026-12-31T18:51:42Z · dev-4s.1.5] Done in sase. (1) On a bead with followers each note/edit shows one label: owner step plus 'Read by N of M followers · K finished before it'. (2) Replies to a person's change collapse to one counted sentence when 3+ agents incl. a follower. (3) REFERENCED BY leaves out owner/follower reads and says how many; JSON unchanged. Beads without followers print as before. Rewrote bead-changes.md, updated bead-cli-inspection.md, added research index row and sase/dev README routes. Verified: new tests incl. a recorded finished eight-agent bead (no more lines than without follower records; 41 vs about 61); TUI delivery snapshot regenerated and viewed; sase tool run -k check passes every stage and the scoped tests except fmt (sase-backed docs), which fails only because the linked sase-core checkout has %role and this base predates sase a0d270c2b5 (not from this diff). Caveat: 'finished before it' on a note counts followers that had started finishing; a killed follower counts as not read there, while FOLLOWERS judges it by time.

## Dependencies

- **Blocks:** [dev-4s.1.11](dev-4s.1.11.md) ◐ · ⧖ 2026-12-30
- **Depends on:** [dev-4s.1.4](dev-4s.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.5](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.5/README.md) | [dev-4s.1.5](dev-4s.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`a3c23ce`](https://github.com/bugyi-life/dev/commit/a3c23ce125f77e6f95264c057061965d80d0bc01) | docs(readme): add sase to public repository research | [dev-4s.1.5](dev-4s.1.5.md) | 2026-12-31 13:52:41 EST |
| dev--research | [`dev--research@6def8bc`](https://github.com/bugyi-life/dev--research/commit/6def8bc631d4aebd2b1e3db74c0d22b24bc92a5d) | docs(research): index the bead followers report under sase | [dev-4s.1.5](dev-4s.1.5.md) | 2026-12-31 13:53:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4s.1.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-4s.1.7][2] | Sibling state and notes for the contribute phase | 3 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.5/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md

<!-- sase:referenced-by:end -->
