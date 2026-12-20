# Bead: dev-z.3 — sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout

[Bead Pages](../README.md) / [dev-z](README.md) / dev-z.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.3` · **Size:** large
**Created:** 2026-12-19 15:50:05 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

## Description

sase-bob-bridge: Deliver Phase 3 in sase-bob — upgrade BobClient for sase_block requests (fail-closed on mismatch), add optional sase_block field on bob beads, run analyze_sase_block before qualify_exposure to resolve +project overrides and dynamic output stores, enforce the $(...) policy, verify exact block digests at launch admission, and retain #agent_plan/#agent_research as deprecated dual-read fallbacks.

## Notes

[2026-12-20T05:55:39Z · dev-z.1.1.11.land] Handoff from dev-z.1 / dev-z.1.1 (sase-core-dispatch, landed after dev-z.1.1.11):
- Final verified revisions:
  - sase-core: 5e5996f3ee4eb693b7df196f9cb694add4d758d4
  - sase: 3f42b610a8129cd8f3063d289af5270d53116633 (sase-core-revision.txt = 5e5996f3ee4eb693b7df196f9cb694add4d758d4)
  - sase-research-artifacts: 793471ec6b995d06eb0b6987f96937d7565ae3a4
- Analyzer interface:
  - Python adapter: sase.macro.sase_block.analyze_sase_block(text, *, project=None, include_macros=True, project_targets=None, macros=None, include_aliases=True) -> SaseBlockAnalysis.
  - Two-pass resolution pattern: Pass 1 (include_macros=False) exposes leading_project_refs, top_level_project_refs, explicit_project_identity, and syntax diagnostics; Pass 2 (project=<effective>) resolves macros, worker_macros, dispatch_macros, planning_markers, plan_requested, linker_requested, has_unresolved_controls, output_stores, has_command_substitution, sets_model, directives, errors, has_errors, and diagnostics.
  - Rust PyO3 bindings (sase_core_rs): analyze_sase_block, sase_block_analysis_wire_schema_version (1), validate_task_dispatch.
  - Input contract: exact dedented UTF-8 block interior; rendered controls lock canonical directive multiset and Jinja-free directive raw text, and worker framing (: / ::) binds as trailing positional bead argument.
- Verification evidence:
  - sase-core: TMPDIR=/tmp sase tool run check passed (run 940e520542dc8a177d1fd2366eca5fb2; 8445 tests including sase_core, sase_core_py, sase_gateway, sase_macro_lsp, script-test).
  - sase: GIT_EDITOR=true sase tool run -k check passed all 20 non-symvision stages (run 800f57a302d1c88fe8f28fd057997f1f; symvision failed only on 5 pre-existing sase-bob URI pragmas tracked in dev-10); pytest with PYTHONPATH=sase-research-artifacts/src passed 196 focused tests and 3605 bead/macro tests with 0 skipped.
  - sase-research-artifacts: sase tool run check passed (run d5871efcf71745c61155c40028b230c6, 204 passed) and just test-wheel passed (4/4 wheel tests against local sase-core 5e5996f3 and sase 3f42b610a8).

## Dependencies

- **Depends on:** [dev-z.1](dev-z.1.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.2](dev-z.2.md) ◐ · ⧖ 2026-12-19
- **Blocks:** [dev-z.4](dev-z.4.md) ◐ · ⧖ 2026-12-19
- **Blocks:** [dev-z.5](dev-z.5.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3/README.md) | [dev-z.3](dev-z.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.11.land][1] | Need dev-z.3 scope for recording analyzer interface and revisions handoff | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md

<!-- sase:referenced-by:end -->
