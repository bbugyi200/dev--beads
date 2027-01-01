# Bead: dev-4f.1.6 — Prove the saved-diff path (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.6` · **Size:** medium
**Created:** 2026-12-30 16:19:54 EST · **Closed:** 2026-12-30 20:42:17 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

save: record one saved diff per code repository, keep committing to sidecars, and prove the path end to end.

## Notes

[2026-12-30T23:29:38Z · dev-4f.1.6] Sandbox proof passed with a stub model and real host finalizers/stitch subprocesses. Both agents changed README.md with the same frozen filename second and added a binary file. The first also changed a linked repo and wrote a research report. All three patches applied to their clean bases and the report reached its bare remote as a commit. For results, read commit_results.json rows with method=create_proposal, repo_name (main or opened name), cwd, diff_path (absolute), diff_sha256, run_id and repository_digest. Skip ordinary commit diff snapshots. Cleanup/retry, corrupt proof and protected-path tests passed. Repository check and live LaunchApproval proof still pending.

[2026-12-31T01:18:04Z · dev-4f.1.6] PROPOSED FOLLOW-UP: Recheck dev-4f block diagnostic expectations during integration — ten failures in test_work_sase_block.py, test_work_sase_block_cli.py and test_work_sase_swarm.py reproduce on clean sase 91851c0a76 and the updated tree with core 75afad7c. The new core rejects %dispatch and diagnoses reserved identities or competing swarms before the older checks run. ToolRun 3742e6b01b7bcea1ea3b3c18b4f9b8fe. Check dev-4f.1.4 and dev-4f.1.8 before opening a duplicate.

[2026-12-31T01:18:16Z · dev-4f.1.6] PROPOSED FOLLOW-UP: Already tracked by dev-t — test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails because Rich wraps a deep checkout path at 80 columns. Same failure on clean base 91851c0a76 and updated tree, ToolRun 3742e6b01b7bcea1ea3b3c18b4f9b8fe.

[2026-12-31T01:18:48Z · dev-4f.1.6] Source verification complete for the save implementation. SASE check 3742e6b01b7bcea1ea3b3c18b4f9b8fe passed all lint, validation and docs gates with SYMVISION_EXTERNAL_REPO_PATHS pointing to the opened sase-bob. Tests had 74,743 passes and 14 failures. Fixed the three changes in scope (shared macro prompt, unmodified dispatch input, typed stitch fixture), then replayed the 14 tests on both trees. The same 11 failures remained on each, detailed in the two follow-ups. All 169 focused tests passed after the fixes. Ruff, mypy on 18 Python files and git diff --check passed. No epic symbols. Only the planned LaunchApproval and monitored live proof remain for save4f-alpha and save4f-beta. This is a staged handoff for verification.

[2026-12-31T01:41:43Z · dev-4f.1.6--2] Live proof for Phase save — patch checks passed, required live metadata failed. LaunchApproval launch-10f38d32-661b-4961-b2c5-99d20712e3bd dispatched both helpers. Monitor egnf1mw8pp9p exited 2 on the project filter. Rechecking the same runs with sase agent wait -j -t 5s -p gh_bbugyi200__dev save4f-alpha save4f-beta exited 0. Both completed with successful host finalizers. No relaunch.

Each run has exactly one create_proposal row in commit_results.json. The run_id, primary workspace cwd and absolute diff_path matched the run records. Both accepted submissions name main. Under gh_bbugyi200__dev/artifacts/ace-run/202612/30 the independently computed SHA-256 values are
• save4f-alpha 20261230202253/commit_diffs/001.diff (202 bytes) 68c6ee68425c7e0b82a963e91af4c45763a59bc59efeefdcd8ac1a0df29f4a6e
• save4f-beta 20261230202303/commit_diffs/001.diff (201 bytes) ad1238ec3f8792e994cb09aa408e678446a9bd3ab74bf8bb1722bf43fb579fea

Files and bytes are distinct. Each matches its own legacy result file byte for byte. Separate temporary Git indexes initialized with git read-tree at both agents’ reported base a5a0349dc5cd0509f7796531f70ed92076852cf8 passed git apply --cached --check and git apply --cached. Each added only sase-proposal-proof-dev-4f.txt (100644) with exactly “proposal alpha” or “proposal beta” followed by one LF. No code commit or commit SHA in either run, no file in any local ref or reflog, and remote dev main still equals the base. Worktree and real index unchanged.

[2026-12-31T01:41:49Z · dev-4f.1.6--2] LAND FALLBACK REQUIRED — use the Phase save refusal branch for fork code changes per plan:202612/swarm_blocks.md. Both live commit_results.json rows lack repo_name, diff_sha256 and repository_digest. Their result paths also differ from diff_path. Independent hashing establishes the patch bytes but cannot verify a missing host-recorded hash. The new verified_proposal in sase f19b3b1a8c rejected both original rows with each run’s actual accepted main obligation and digest.

Both agent_meta.json code_identity records and sase version identify host 3602067333, a confirmed ancestor of f19b3b1a8c. The save implementation landed in sase, but the running host predates the marker writer and verifier changes. LaunchApproval uses that host. The plan bars global installs, and editing completed evidence cannot establish what the host verified before cleanup. No in-scope repair of these completed runs was possible. The source and sandbox checks in notes 1 and 4 stand. The required live metadata proof remains unmet.

[2026-12-31T01:42:04Z · dev-4f.1.6--2] PROPOSED FOLLOW-UP: Resolve project aliases in sase agent wait or document the project key requirement — monitor egnf1mw8pp9p and a bounded repeat both returned exit 2 for -p dev save4f-alpha save4f-beta. Using -p gh_bbugyi200__dev found both completed agents and returned 0. This lookup issue is independent of the missing live metadata.

[2026-12-31T01:42:17Z · dev-4f.1.6--2] Verified the two distinct live patches at their reported base with isolated Git indexes. Only the intended alpha and beta lines were added and neither run committed code. Live metadata proof failed on the older host 3602067333. Recorded evidence and the required fork refusal fallback for land. No epic symbols. The dev repository has no Justfile, so I also checked the sase Justfile at f19b3b1a8c and current remote master 91bc5342ac.

## Dependencies

- **Depends on:** [dev-4f.1.1](dev-4f.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.7](dev-4f.1.7.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.6](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.6.md) | [dev-4f.1.6](dev-4f.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.10][1] | Need what earlier phases landed, for the land phase | 1 |
| read-by | [agent:dev-4f.1.13][2] | Learn what earlier phases landed and left for the proof phase | 1 |
| read-by | [agent:dev-4f.1.6][3] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-4f.1.7][4] | Need saved diff ledger format from the dependency phase | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.10.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.13/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.1.6.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.7/README.md

<!-- sase:referenced-by:end -->
