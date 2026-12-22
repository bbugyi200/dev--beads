# Bead: dev-z.2.1 — Give Bob tasks one reusable SASE block and protect it across reads and writes

[Bead Pages](../README.md) / [dev-z.2](dev-z.2.md) / dev-z.2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) · **Assignee:** `dev-z.2.1.land`
**Created:** 2026-12-19 16:09:24 EST · **Closed:** 2026-12-20 06:40:00 EST
**Plan:** [202612/bob\_cli\_sase\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_cli_sase_blocks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_cli_sase_blocks.md

<!-- sase:links:end -->

## Description

Bob CLI recognizes and preserves one opaque Zone 3 recipe per task, refuses unsafe changes, exports exact requests v2, and supports new and existing tasks in capture grammar 52. The bridge and desktop teams can consume tested contracts without guessing at Markdown or capture syntax.

## Notes

[2026-12-20T11:09:15Z · dev-z.2.1.land] Follow-up triage by dev-z.2.1.land (all PROPOSED FOLLOW-UP notes across dev-z.2.1.1..12):
- dev-z.2.1.2 #1 (refresh 9 bob-plugins vector mirrors for RF2, RQ6, RQ29-31, TA13, plus TA25-30/RL76-86/RW100-108): causally linked to active legend epic dev-z (Phase 4a dev-z.4 owns bob-plugins parity); recorded DISCOVERED ISSUE on dev-z instead of creating a standalone task.
- dev-z.2.1.5 #1 (part 2 — bob-cli ref_library::tests::extra_pass_and_additive_id_resolution_agree_on_the_fixture wall-clock timing flake in src/native/ref_library/tests.rs:1151-1155): created ready small task(flake) bead dev-14 linked related to bead:dev-z.2.1.5.
- dev-z.2.1.3 #1, dev-z.2.1.5 #1 (part 1), dev-z.2.1.9 #2 (settled_day_survives_production_reconcile_twice /tmp/bob_sync.lock contention): declined — already resolved in bob-cli ad825fff (TestEnvGuard isolates BOB_VAULT_SYNC_LOCK_FILE in src/native/capture/took/assemble.rs).
- dev-z.2.1.8 #1 (update decisions:task-block-anatomy for Zone 3 SaseBlock): declined — already resolved in dev-z.2.1.12 via bob-cli 050bd1a0 (decisions:task-owned-sase-blocks authored; decisions:task-block-anatomy marked superseded-in-part).
- dev-z.2.1.9 #1 (clean-base rustfmt on task_block_layout.rs and task_children/tests.rs from f2d47949): declined — already resolved in subsequent epic commits (cargo fmt --all -- --check passes cleanly on bob-cli 050bd1a0).
- dev-z.2.1.10 #1 (highlights::youtube_create chapter extraction failure from fd2daf4f): declined — already resolved in bob-cli 59eb46b5 (src/native/highlights_ref/youtube/chapters.rs restored nested marker/markerKey lookup).
- Bonus live hit during dev-14 sync: corroborated existing task(ci) bead dev-u (+1 -> +2) for ambient GIT_EDITOR=false breaking managed bead sync git rebase --continue.
Landing verification also uncovered four remaining SASE-payload/container-fence isolation bugs caused by dev-z.2.1 in bob-cli (capture_parse::attach_gmail_spans evicting sase_block_payload, capture_parse::relation_grammar_for & new_template using unmasked input, gmail::ids::code_ranges using a 0-3-space fence loop so bob gmail link scans inside tab-indented sase fences, and gmail::sync::scan::fenced_lines trimming indentation); authoring a bounded landing-fixes tale to resolve them and complete dev-z.2.1 + dev-z.2 closeout.

[2026-12-20T11:40:00Z · dev-z.2.1.land--code] Verified all 12 phases, non-epic integration (8dd9c34d, fd2daf4f), follow-up triage (dev-14 flake bead, dev-z DISCOVERED ISSUE for 9 bob-plugins mirrors, dev-u +1, declined resolved proposals), 4 SASE/Gmail/capture-parse isolation fixes, just check, and just docs-check.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.2.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md) | [dev-z.2.1](dev-z.2.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@15e1516`](https://github.com/bbugyi200/dev--plans/commit/15e15164857836199ceaf3046ee86671ece24569) | docs(plans): mark bob-cli SASE block epic and landing-fixes done | [dev-z.2.1](dev-z.2.1.md) | 2026-12-20 06:41:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.2.1.10][1] | Verify parent epic DECISIONS and plan alignment before final checks | 3 |
| read-by | [agent:dev-z.2.1.3][2] | Need parent epic DECISIONS and context for dev-z.2.1.3 | 2 |
| read-by | [agent:dev-z.2.1.4][3] | Need epic decisions before implementing phase work | 1 |
| read-by | [agent:dev-z.2.1.5][4] | Need epic plan and DECISIONS | 1 |
| read-by | [agent:dev-z.2.1.6][5] | Need epic DECISIONS, design file, and phase notes for zone-writers | 2 |
| read-by | [agent:dev-z.2.1.7][6] | Need parent epic decisions that govern transfer behavior | 1 |
| read-by | [agent:dev-z.2.1.8][7] | Need the epic decisions governing this phase | 1 |
| read-by | [agent:dev-z.2.1.9][8] | Check epic notes and decisions for existing clean-base follow-ups | 3 |
| read-by | [agent:dev-z.2.1.land--code][9] | Need parent link and close result after sase bead close | 2 |
| read-by | [agent:dev-z.land][10] | Need the child epic notes and close evidence | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.5/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.6/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.7/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.8/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.9/README.md
[9]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md
[10]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
