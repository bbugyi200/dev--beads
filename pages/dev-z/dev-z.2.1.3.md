# Bead: dev-z.2.1.3 — Protect task recipes during signed Markdown writes

[Bead Pages](../README.md) / [dev-z.2.1](dev-z.2.1.md) / dev-z.2.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.3` · **Size:** medium
**Created:** 2026-12-19 16:09:24 EST · **Closed:** 2026-12-19 18:14:50 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

## Description

protect: Extend both signed-agent guards across complete before/after batches. Refuse additions, changes, deletions and swaps even on unarmed tasks while allowing exact task moves and authorized dispatch consumption. Exercise previews.

## Notes

[2026-12-19T23:05:35Z · dev-z.2.1.3] PROPOSED FOLLOW-UP: Isolate BOB_VAULT_SYNC_LOCK_FILE in settled_day_survives_production_reconcile_twice — src/native/capture/took/assemble.rs races on /tmp/bob_sync.lock during parallel cargo test --lib runs (passed 1/1 when rerun alone)

[2026-12-19T23:14:50Z · dev-z.2.1.3] Completed dev-z.2.1.3 (protect): extended agent_tags write guards across full Markdown batches with 5-pass sase block ownership comparison, lazy signer lookup, explicit NoteTaskSettings threading in capture/hooks/vault_rewrite/host_catalog/records/task-edit previews, and verbatim fence preservation in capture_work_log, task_complete/tree, and agents/{anchor,refuse,bind,accept}. Verified after final edit: cargo fmt --all -- --check, git diff --check, just lint (exit 0); --lib suites (agent_tags 16, task_status_hooks_write 51, vault_rewrite 21, vault_sync 16, host_catalog 47, records 177+1 ignored benchmark, collect_done 197, task_move 95, task_merge 70, task_split 17, task_relate 9, capture_work_log 9, task_complete::tree_tests 14, agents:: 118, capture agent_signature 6 & preview_context 11, settled_day_survives_production_reconcile_twice 1 alone — all 0 failed), bob-obsidian-assets & --doc (0/0), and --test cli suites (capture:: 2603, records:: 105, task_move:: 27, task_split:: 2, task_merge:: 19, task_relate:: 22, move_done:: 26, agents 55 — all 0 failed). Recorded PROPOSED FOLLOW-UP for /tmp/bob_sync.lock test isolation in assemble.rs.

## Dependencies

- **Depends on:** [dev-z.2.1.2](dev-z.2.1.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.2.1.5](dev-z.2.1.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md) | [dev-z.2.1.3](dev-z.2.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.3][1] | Confirm bead state and any notes | 3 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md

<!-- sase:referenced-by:end -->
