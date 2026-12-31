# Bead: dev-4f.1.6 — Prove the saved-diff path (sase)

[Bead Pages](../README.md) / [dev-4f.1](dev-4f.1.md) / dev-4f.1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4f.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4f.plan.md) · **Assignee:** `dev-4f.1.6` · **Size:** medium
**Created:** 2026-12-30 16:19:54 EST
**Plan:** [202612/swarm\_blocks.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/swarm_blocks.md)

## Description

save: record one saved diff per code repository, keep committing to sidecars, and prove the path end to end.

## Notes

[2026-12-30T23:29:38Z · dev-4f.1.6] Sandbox proof passed with a stub model and real host finalizers/stitch subprocesses. Both agents changed README.md with the same frozen filename second and added a binary file. The first also changed a linked repo and wrote a research report. All three patches applied to their clean bases and the report reached its bare remote as a commit. For results, read commit_results.json rows with method=create_proposal, repo_name (main or opened name), cwd, diff_path (absolute), diff_sha256, run_id and repository_digest. Skip ordinary commit diff snapshots. Cleanup/retry, corrupt proof and protected-path tests passed. Repository check and live LaunchApproval proof still pending.

[2026-12-31T01:18:04Z · dev-4f.1.6] PROPOSED FOLLOW-UP: Recheck dev-4f block diagnostic expectations during integration — ten failures in test_work_sase_block.py, test_work_sase_block_cli.py and test_work_sase_swarm.py reproduce on clean sase 91851c0a76 and the updated tree with core 75afad7c. The new core rejects %dispatch and diagnoses reserved identities or competing swarms before the older checks run. ToolRun 3742e6b01b7bcea1ea3b3c18b4f9b8fe. Check dev-4f.1.4 and dev-4f.1.8 before opening a duplicate.

[2026-12-31T01:18:16Z · dev-4f.1.6] PROPOSED FOLLOW-UP: Already tracked by dev-t — test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails because Rich wraps a deep checkout path at 80 columns. Same failure on clean base 91851c0a76 and updated tree, ToolRun 3742e6b01b7bcea1ea3b3c18b4f9b8fe.

[2026-12-31T01:18:48Z · dev-4f.1.6] Source verification complete for the save implementation. SASE check 3742e6b01b7bcea1ea3b3c18b4f9b8fe passed all lint, validation and docs gates with SYMVISION_EXTERNAL_REPO_PATHS pointing to the opened sase-bob. Tests had 74,743 passes and 14 failures. Fixed the three changes in scope (shared macro prompt, unmodified dispatch input, typed stitch fixture), then replayed the 14 tests on both trees. The same 11 failures remained on each, detailed in the two follow-ups. All 169 focused tests passed after the fixes. Ruff, mypy on 18 Python files and git diff --check passed. No epic symbols. Only the planned LaunchApproval and monitored live proof remain for save4f-alpha and save4f-beta. This is a staged handoff for verification.

## Dependencies

- **Depends on:** [dev-4f.1.1](dev-4f.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.7](dev-4f.1.7.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.6](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.6/README.md) | [dev-4f.1.6](dev-4f.1.6.md) | 0 |
