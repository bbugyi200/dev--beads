# Bead: dev-3m.1 — Let a new agent finish a failed Bob task

[Bead Pages](../README.md) / [dev-3m](README.md) / dev-3m.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.land`
**Created:** 2026-12-29 10:25:31 EST · **Closed:** 2026-12-30 01:16:20 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_failed_run_takeover.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:dev-46][2] | dev-3m.1 added bob's --resume option and the ledger takeover that this fix can build on |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-46/README.md

<!-- sase:links:end -->

## Description

When a Bob task's agent has failed, launching another agent on its plan or bead takes over the same bead, the same Agent Card goes back to Running and then Review, and a launch is refused while the earlier agent may still be working.

## Notes

[2026-12-30T06:15:34Z · dev-3m.1.land] Follow-up triage by the land agent. dev-3m.1.5 note 1 (publication test fails on long paths): already dev-t, +1 with my own reproduction at sase 6467804bd9. dev-3m.1.6 note 2 (symvision without a linked sase-bob): already dev-10, +1; I could not reproduce it at 6467804bd9. dev-3m.1.8 note 1 (dropping a Failed card leaves the replacement running): declined, because docs/dispatch.md under Card actions already says that a drop after launch never kills a live worker, and to cancel the task or its bead to stop it. Plan follow-up 'cards that stay Failed after an epic phase is retried': filed as dev-46, reproduced on sase-bob ab41eb9. Plan follow-up 'SASE updates that crash running agents': already sase-1jf, +1 with the report's two incidents; not rechecked, because I found no host records of those runs.

[2026-12-30T06:16:20Z · dev-3m.1.land] Verified while landing. All eight phases are closed and their commits are on main or master: sase-bob ea3c8af, 8b2a295, e12a70b, ab41eb9; bob-cli bb22b20f1; sase-core 6d3e483b; sase de3d81d167, 94034e7910, 88654079b8, 6467804bd9. I read the source against the plan and the five decisions. No NO COMMIT notes.

Tests on the merged tree (sase 6467804bd9, sase-core 5307ec6b, sase-bob ab41eb9, bob-cli 6a5b0d2c3): all nine real-bob and real-SASE rescue cases pass, and so do test_takeover.py, the sase-bob unit suite, ruff and mypy, the takeover, coder and held-gate tests in sase, just symvision, the bob-cli agents tests and the sase-core rule tests. Not run: the other real-SASE e2e files, five cases of which dev-3o tracks.

Integration: I looked at everything that landed since the epic started. The two that touch the same ground, held gates that reopen after an update (sase 002aed6d24) and the bead store lease (sase-bob b3aacda), need no change here. No code was left to write. The updated /bob_claim skill had landed but was not deployed, so I deployed it from landed code (chezmoi 378c21c6). That run also brought sase_gate, sase_handoff and sase_run up to date.

No released bob has --resume yet: v0.10.0 is older than bb22b20f1. The source build on athena has it. On a machine without it, a rescued card stays Failed while the new agent works and still moves to Review at the end. Do not press Run again on such a card: it would stop the new agent.

Follow-ups: dev-t, dev-10 and sase-1jf got a +1, dev-46 is new, and the dropped-card proposal was declined as documented behaviour. Details are in the note above.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.land/README.md) | [dev-3m.1](dev-3m.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@97621bc`](https://github.com/bbugyi200/dev--plans/commit/97621bcaa047a604459fac2136297ab8b63eb43b) | chore(plans): mark bob\_failed\_run\_takeover done | [dev-3m.1](dev-3m.1.md) | 2026-12-30 01:18:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.5][1] | Epic notes | 1 |
| read-by | [agent:dev-3m.1.7][2] | Check epic notes style for dev-3m.1.7 handoff note | 2 |
| read-by | [agent:dev-42][3] | Count plans that use the cross-repo memory decision workaround (dev-1p) | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.5/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.7/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-42/README.md

<!-- sase:referenced-by:end -->
