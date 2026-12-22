# Bead: dev-z.3.1 — sase-bob sase\_block reader, static exposure checks, $(...) gate, and dual-read rollout

[Bead Pages](../README.md) / [dev-z.3](dev-z.3.md) / dev-z.3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.land`
**Created:** 2026-12-20 06:52:54 EST · **Closed:** 2026-12-20 14:06:07 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_bob_bridge.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md

<!-- sase:links:end -->

## Description

Deliver Phase 3 (dev-z.3) in sase-bob so BobClient reads v2 sase_block requests fail-closed, static analysis resolves +project overrides and dynamic output stores before qualify_exposure, $(...) blocks require explicit human gate confirmation even under approved launch authority, launch admission verifies exact block digests, and legacy #agent_plan/#agent_research tags keep working as deprecated dual-read fallbacks.

## Notes

[2026-12-20T15:16:16Z · dev-z.3.1.land] Landing audit and follow-up triage (all five proposals). Read the plan, parent phase and all nine notes on four closed children. No NO COMMIT notes. Verified the four commits 3634233 (v1/v2 models, schema, adapter and doctor), aca0991 (two-pass routing and store checks), 37ca679 (v10, draft and individual command-substitution gates with digest recheck under both authorities), fbc2003 (real-driver tests and docs). 7072cfc..origin/main contains only these four, diff --check clean. No concurrent dev or bob-cli changes. Reviewed upstream SASE through e786a8d86d (agent image API is separate from existing host import), core a36a9628 (alias fixtures), research 889223f (bound swarm identity preserved). No conflicting integration edits. No epic-symbol entries. Isolated installed doctor reports analyzer OK and requests v2 with bob 746677a. No host install or restart.

dev-z.3.1.1 #1, .2 #1 and .3 #1 are one pre-existing source test setup problem. Filed ready CI task dev-15 (small). Five research nodes failed on pre-epic 7072cfc and three on fbc2003 in a wheel-based probe. The phase workers confirmed matching source Rust core plus the research provider restores the check. No separate duplicate tasks. dev-z.3.1.1 #2 belongs to this epic, retained for the tale. Recreated the same block revision in a throwaway recorder vault with bob 746677a. The v2 digest and intent_digest are 4b73ca59bc00 and a9aa47eb29db, but the hand-derived fixture still uses v1 234ada6d5833 and c0271fa42141. Keep separate v1 coverage. dev-z.3.1.4 #1 filed as ready CI task dev-16 (large). Real direct-claim bead_draft RuntimeError repeated with phase 4 stashed. The plain-task lookup and draft payloads are identical in ClaimHarness on 7072cfc and fbc2003, and machine_store and draft_bead are unchanged. The exact real-sandbox cause remains unverified. Recheck in the tale and fix here if block-related.

DISCOVERED ISSUE: Combined research and planning skips modes.plan and sizes medium even when plan=true. Confirmed with both a fake and real isolated Bob scan. Preview can allow a refused block. Redo can claim after a block is added or a recovered bead is altered, and changing reserved text leaves redo deferred or raises in claim. Claim delivery also ignores the block linker setting. Paused cmdsub staging mislabels the request as changed. Real tests compile direct only, strip whitespace and lack a block sentinel on the public project. Keep this epic and dev-z.3 open for the landing tale.

[2026-12-20T19:06:07Z · dev-z.3.1.land] Landing verified by a relaunched dev-z.3.1 lander. The prior land session was killed before its finalizer and its sase-bob checkout was discarded, so the approved tale plan:202612/finish_sase_bob_bridge.md was re-implemented and verified here.

STEP 1 (verify): read the plan, parent phase dev-z.3 and all 9 notes on the 4 closed children; no NO COMMIT notes. Reviewed the phase commits in source: 3634233 (v1/v2 request models, sase_block bead fields, analyzer adapter, doctor), aca0991 (two-pass analysis, +project override, dynamic stores), 37ca679 (v10 ledger, bead persistence, cmdsub gates, digest recheck), fbc2003 (real-binary E2E, docs). Decisions honored: gate_confirm (individual human gate for $(...) under both authorities, never granted); rust-core-required (all analysis through the sase.macro.sase_block adapter); project labels never keys; no block text in the ledger, rows, or notifications; #agent_plan/#agent_research dual-read fallbacks retained.

REMAINING EPIC WORK FINISHED HERE (sase-bob):
(1) sase_block.py checks planning independently of research. A planning swarm keeps research delivery, is size large, and needs both modes, enforcement, research support and delegated close. Block size is large iff plan_requested. New decide_sase_block/SaseBlockDecision lets scan and preview report the authored block's own decision: preview shows refusals and derived size/stores, and a disabled #plan never previews as an allowed #agent. Intake's later_epic row now names the block step to drop.
(2) New block_reservation.py holds the shared live/stored/derived drift checks, used by draft, reactions, claim and launch_gate. Redo captures the recipe once; a drifted or tampered recovered bead holds as changed with no duplicate bead or budget debit. Claim returns a safe reservation_changed conflict instead of a raw ValueError and uses the reserved linker for block delivery. The launch gate keeps the real recheck reason, and transient $(...) holds resume into a fresh individual gate.
(3) Genuine recorded v2 fixture: record_bob_fixtures.py --only agents_requests_v2, two byte-identical recordings, v1/v3 fixtures unchanged. Real blocks E2E strengthened per plan: exact payloads, planning swarm, dry-run compiler, both gate digests, strict private-marker scan, zero drafts on refusal and retick, override and legacy-conflict cases. dev-16 claim fixture fix re-applied; leftover sandbox gh responder fixed. The authority E2E now expects launched (sase-core approved_launch: a proven launch is terminal and never released). Docs updated.

STEP 2 (integrate): rebased onto sase-bob 96e585e/94d0d9a (bob-cli-117.1) and 0b03780/47fe0d3/aa39db5 (bob-cli-11d.5-.7) and resolved the test/doc conflicts. bob-cli 430bab8b keeps the direct sase fence out of snapshot rows, so the new mirror never duplicates the recipe. Upstream sase f0970fc596/76a9dce932, core 50ef7144 and research 6d1b34c need no further sase-bob change from this epic.

VERIFICATION: on base 0b03780, sase tool run check passed (ruff, format, mypy strict, 1551 passed, 90.72% coverage). Full just e2e with debug bob 430bab8b, source sase/core, research provider and capture fixture: 72 passed, 6 skipped, 1 failed. The failure, test_real_privacy_sentinels_cover_return_redo_grants_and_logs, has 84 hits, all on bob-cli-11d.2 snapshot leaves, and fails identically on clean 0b03780. On the current base aa39db5 with sase 76a9dce932: lint and mypy clean; 1555 passed, 42 failed, the same set as clean aa39db5 (upstream bob-cli-11d.6/.7 breakage). Real blocks and claim E2E pass there, and the fixture/redo/authority failures reproduce on clean aa39db5. git diff --check clean. No --epic-symbol entries; dev and sase-bob have no symvision recipe.

PROPOSAL OUTCOMES: dev-z.3.1.1 #1, .2 #1 and .3 #1 go to existing ready task dev-15 (research provider missing from source setup; this landing needed it again). dev-z.3.1.1 #2 is done here (genuine v2 fixture). dev-z.3.1.4 #1 is dev-16 (closed; its lost fix is re-applied here and noted on dev-16). New: the snapshot-leaf privacy node and red upstream main are recorded as DISCOVERED ISSUE notes on active epic bob-cli-11d; no new task created. Intake later_epic copy was caused by this epic and fixed here.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.land/README.md) | [dev-z.3.1](dev-z.3.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@5dd8cda`](https://github.com/bbugyi200/dev--plans/commit/5dd8cdaed0677009683e443e4057dab0c0891251) | docs(plans): mark the sase-bob bridge epic and its landing tale done | [dev-z.3.1](dev-z.3.1.md) | 2026-12-20 14:08:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Check dev-z.3.1 child epic phase status for overlap with bob-cli-11d | 1 |
| read-by | [agent:dev-z.3.1.1][2] | Need the epic decisions and design | 1 |
| read-by | [agent:dev-z.3.1.2][3] | Need parent epic scope and decisions | 1 |
| read-by | [agent:dev-z.3.1.4][4] | Need epic DECISIONS and scope for phase 4 | 1 |
| read-by | [agent:dev-z.3.1.land][5] | Need the epic scope, children, and linked plan file | 2 |
| read-by | [agent:dev-z.land][6] | Need the child epic notes and close evidence | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.1.land.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
