# Bead: dev-z.1.1 — Compile task-owned SASE blocks into bead-bound launches

[Bead Pages](../README.md) / [dev-z.1](dev-z.1.md) / dev-z.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.land`
**Created:** 2026-12-19 16:01:27 EST · **Closed:** 2026-12-20 00:55:49 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_block_dispatch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md

<!-- sase:links:end -->

## Description

Give editors, intake and bead work one static block contract and launch direct tasks and declared research swarms with deterministic owners.

## Notes

[2026-12-20T00:52:05Z · sase-21n.land] DISCOVERED ISSUE: During sase-21n landing on sase master 4974a9c14f, just symvision reports TaskDispatch, parse_task_dispatch and validate_task_dispatch as unused public symbols in src/sase/macro/task_dispatch.py from 33968893bb (dev-z.1.1.7). Existing loaders consume only task_dispatch_from_mapping and tests do not count. Please wire intended consumers or privatize internal definitions during dispatch integration. The other three ACE symbols are tracked separately by sase-21n.

[2026-12-20T02:48:23Z · dev-z.1.1.land] LANDING NOTE (dev-z.1.1.land, pass 1): verified, with remaining epic work handed to a child epic.

Verified:
- All 10 phases are closed, each with a commit.
  - sase-core: c23f4e79, 98f2474e, 6433633c, 7ec015d8, c971c17c.
  - sase: f73ccb2003, 33968893bb, 3f2f0ccef1, aabfcc85a8, b8b793ccbb.
  - sase-research-artifacts: 4108508, 793471e.
- dev-z.1.1.1's NO COMMIT (incomplete) note is superseded by its escalated rerun's commit 98f2474e.
- Epic note #1 (symvision on TaskDispatch, parse_task_dispatch and validate_task_dispatch) is resolved by dev-z.1.1.9. Symvision at b8b793ccbb reports only the 5 known sase-bob URI pragma errors.
- The sase pin sase-core-revision.txt = c971c17c is the final core commit.
- Checks:
  - Plugin `sase tool run check` passed (run 2cea7963024bf2d6383fc71265da2a96; 204 tests, none skipped), and `just test-wheel` passed (4).
  - sase `sase tool run check` (run 59101acf4e6a97e6063d0dd7ea5514c6) passed every stage up to symvision, then stopped there only on the dev-10 pragma errors.
  - Direct pytest -n 8 over tests/test_bead, tests/macro, test_macro_sase_block, test_macro_task_dispatch_host and the jinja parity tests: 3545 passed, 1 skipped. The skip is the real-plugin host test against the older PyPI plugin.
  - That real-plugin test passes with PYTHONPATH set to the opened plugin src: 42 passed together with the swarm and research suites.
- epic-symbols for dev-z.1.1 and dev-z.1: none.
- Integration: the non-epic sase commits since the epic started (981597b3f1, b4fe4a28b5, 4d2ad9de2a, 4974a9c14f, 96ed677a28) are ACE/TUI, monitor and plan display only. No overlap with bead work, macro loading or research. There were no non-epic core or plugin commits.

Follow-up triage:
- dev-z.1.1.2 #1, sase-core query_cache timing assertion → created dev-11, task(flake), small.
- dev-z.1.1.6 #1, dev-z.1.1.7 #1 and dev-z.1.1.9 #1, symvision sase-bob URI pragmas when sase/repos/linked/sase-bob is absent → created dev-10, task(ci), small. The cause is 640e39937d, not this epic.
- dev-z.1.1.6 #2 and dev-z.1.1.9 #2, test_three_clone_epic_launch_collision_chain → +1 on dev-u. Same GIT_EDITOR=false root cause: it fails with assert 'p-2' == 'p-3' under GIT_EDITOR=false and passes under GIT_EDITOR=true at b8b793ccbb.
- dev-z.1.1.10 #1, multi-line `::` framing extent → caused by the epic, so it stays epic work (child epic).
- The landing found a pre-existing panic in project_tag::prompt_start::clan_summary_end (e3f4506e): project_tag_scan("%clan(x):: summary line\n日本語 more\n+sase do it") panics. No separate task was filed. It shares the epic-caused root cause below, and the same root fix in parse_tag_at covers it in the child epic.

Remaining epic-caused defects, all reproduced through the built binding (they go to the child epic):
1. `parse_tag_at` runs on every payload line start without checking for `+`. Block scan then truncates prose continuation lines and drops `#x::\nbody`. A continuation line starting with a multibyte character panics (PanicException at project_tag/scan.rs:163).
2. analyze_sase_block validates calls without their `: `/`::` payload. `#bd/work_task: dev-7` therefore reports a false missing_required_arg, and the host's explicit-worker bead check would miss `#bd/work_task: dev-8`.
3. `#bob` counts as a worker by name, even when it does not resolve.
4. `+dev +notes` (two leading aliases of one project) gets no multiple_leading_overrides diagnostic, while the LSP silently disables catalogs for it.
5. Host task_dispatch validation reimplements the core validator in Python (decisions:rust-core-required; the plan says "Use core validation"). Loader-level plugin, override and absence tests are missing, and jinja_assist.py scope typing and parity were not extended.
6. Swarm call-extent cross-check: Rust trims trailing whitespace and clips at line actions, so trailing blank lines spuriously fail closed. The single-worker path has no extent check.
7. Rendered-block reanalysis does not compare directives other than identity, %repeat and model. A rendered %dispatch, %wait, %queue or %effort passes.

Declined reviewer findings (not defects, or within the plan):
- The unbound research_swarm now uses `!` owners and a "RESEARCH SWARM" summary. This follows the plan's literal %id forms and its rule to keep task text out of the summary.
- %dispatch is always rejected for research_swarm, because every segment carries %q. That is the plan's "diagnose conflicts before launch".
- Not changed: the hard-coded .linker/.plan suffixes, the misleading %m alternation message, the Python-side output_stores/plan facts, and the editor-vs-loader string bool default difference. All are nits.
- The analyzer does not check for stale declarations. The host compares catalog and analysis dispatch, and the loaders validate declarations.

For the resumed landing: after the child epic lands, recheck pins and checks. Then record for dev-z.3 the analyzer interface (sase.macro.sase_block.analyze_sase_block / binding analyze_sase_block), the final verified revisions and the evidence, before closing dev-z.1.1 and then phase dev-z.1.

[2026-12-20T05:55:49Z · dev-z.1.1.11.land] Resumed landing after child epic dev-z.1.1.11 closed. Rechecked all 11 descendants (dev-z.1.1.1..dev-z.1.1.10 plus dev-z.1.1.11), pass-1 landing note, linked plan plan:202612/task_block_dispatch.md, and cross-repo history: zero non-epic drift across sase-core (5e5996f3ee4eb693b7df196f9cb694add4d758d4), sase (3f42b610a8129cd8f3063d289af5270d53116633, pinned to 5e5996f3ee4eb693b7df196f9cb694add4d758d4), and sase-research-artifacts (793471ec6b995d06eb0b6987f96937d7565ae3a4). All 7 pass-1 landing gaps are resolved and verified: sase-core check run 940e520542dc8a177d1fd2366eca5fb2 passed (8445 tests), sase check run 800f57a302d1c88fe8f28fd057997f1f passed all 20 non-symvision stages (only pre-existing dev-10 sase-bob URI pragmas), sase pytest with PYTHONPATH=sase-research-artifacts/src passed 196 focused and 3605 bead/macro tests (0 skipped), and sase-research-artifacts check run d5871efcf71745c61155c40028b230c6 (204 passed) + just test-wheel (4/4) passed. sase bead epic-symbols dev-z.1.1 is empty. Recorded required handoff note (analyzer interface, final revisions, and evidence) on dev-z.3.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.land.md) | [dev-z.1.1](dev-z.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.10][1] | Need the epic decisions and notes | 1 |
| read-by | [agent:dev-z.1.1.11.land][2] | Need the parent link and previous landing context | 1 |
| read-by | [agent:dev-z.1.1.3][3] | Need parent epic DECISIONS and phase design for block-scan | 2 |
| read-by | [agent:dev-z.1.1.4][4] | Need parent epic DECISIONS and phase list for block-api | 3 |
| read-by | [agent:dev-z.1.1.5][5] | Need the parent epic decisions that govern this phase | 1 |
| read-by | [agent:dev-z.1.1.6][6] | Check parent epic DECISIONS and context | 1 |
| read-by | [agent:dev-z.1.1.8][7] | Need epic DECISIONS that bind swarm-template work | 1 |
| read-by | [agent:dev-z.1.1.9][8] | Need parent epic DECISIONS and status | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.5/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.6/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.8/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.9/README.md

<!-- sase:referenced-by:end -->
