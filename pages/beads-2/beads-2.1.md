# Bead: beads-2.1 — Scheme guard for bug external refs (sase)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.1` · **Size:** small
**Created:** 2026-12-14 22:21:05 EST · **Closed:** 2026-12-14 22:44:49 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

extref-guard: in sase's bug_links.normalize_external_ref, only http(s) URLs reach the URL splitter; any other scheme (bob:) normalizes to empty. Add regression tests across the mirror and TUI callers.

## Notes

[2026-12-15T03:44:33Z · beads-2.1] PROPOSED FOLLOW-UP: Rebuild stale sase_core_rs in agent-opened sase checkouts — in an external sase checkout opened from the dev project, `just install-venv` leaves sase_core_rs 0.44.2 without newer bindings (bead_zombie_plan_tree_snapshot, project_local_commands). As a result, 13 scoped tests fail identically on the clean base: test_cli_close_gate_settle (4), test_snooze_close_regression (3), test_cli_close_note (1), test_check_sase_core_rs_bindings_tool (1), test_cli_work_cleanup_confirm (2), and test_cli_zombies (2). No task bead tracks this yet.

[2026-12-15T03:44:37Z · beads-2.1] PROPOSED FOLLOW-UP: The `sase validate` stage of sase `just check` fails on host state, not code. `init repo --check` wants to create the dev project attachments sidecar (~/.sase/projects/gh_bbugyi200__dev/repos/attachments). That stops `sase tool run check` before the scoped test lane runs. It is unrelated to code, and no task bead tracks it yet.

[2026-12-15T03:44:49Z · beads-2.1] Changed sase src/sase/bug_links.py so normalize_external_ref sends only http/https URLs to the URL splitter. It checks the scheme with an RFC 3986 regex, so name:digits gets the same answer on every Python version. Any other scheme (bob:, file:, mailto:, sase:42, bug:bob:...) now normalizes to "". GitHub issue/PR URLs, http://b/N, bug:sase#42, owner/repo#n, #n, and bare numbers are unchanged. The existing tests still pass. Also changed _attach_external_ref in _artifacts_beads_issue_mutations.py: TUI attach and create now fill external_ref only when it is empty. Before, a bob: identity (already true of bob:req:<digest>) was overwritten by the bug ref; now the bug goes into refs only. New regression tests cover test_bug_links (bob:bob.md#^alt-f -> "", bob:req:0123456789ab -> "", GitHub URL and bug:sase#42 unchanged) and one test per caller: test_external_mirror_identity_index (the identity index skips bob: and alt-f/alt-g no longer collapse), test_artifacts_beads_foreign_external_refs (beads_data link builder and patch index, and the has:bug filter), and test_artifacts_beads_issue_actions (attach keeps bob: identities). With the source change stashed, every new caller test fails; with it, they pass. sase tool run check: every fmt and lint gate passed, including ruff, mypy, and symvision. SASE validation failed on host state (dev attachments sidecar), and committed plans passed. just test-scoped: 2712 passed, 13 failed, and those 13 fail the same way on the clean base because of the stale sase_core_rs wheel. Both issues are recorded as PROPOSED FOLLOW-UP. epic-symbols: none.

## Dependencies

- **Blocks:** [beads-2.10](beads-2.10.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.1/README.md) | [beads-2.1](beads-2.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:beads-2.10][2] | Need sibling phase notes (repo state, follow-ups) to plan rollout | 1 |
| read-by | [agent:research.9e.cld][3] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][4] | Audit phase 1 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.grk][5] | Need proposed follow-ups from the scheme-guard phase | 1 |
| read-by | [agent:research.9e.mus][6] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.grk/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
