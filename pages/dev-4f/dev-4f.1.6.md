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

## Dependencies

- **Depends on:** [dev-4f.1.1](dev-4f.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4f.1.7](dev-4f.1.7.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4f.1.6](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.6/README.md) | [dev-4f.1.6](dev-4f.1.6.md) | 0 |
