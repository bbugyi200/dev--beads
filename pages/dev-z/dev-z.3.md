# Bead: dev-z.3 — sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout

[Bead Pages](../README.md) / [dev-z](README.md) / dev-z.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.3` · **Size:** large
**Created:** 2026-12-19 15:50:05 EST · **Closed:** 2026-12-20 14:06:07 EST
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

[2026-12-20T11:39:13Z · dev-z.2.1.land--code] Handoff from dev-z.2.1 / bob-cli-foundation (Phase 2), after landing isolation fixes.

Landed bob-cli contract is built on 050bd1a0b1c3557c890ea722a83b4073fec50dfb plus this turn's Gmail/capture-parse SASE isolation landing fix (mask SASE before Gmail scan and skip SaseBlockPayload in attach_gmail_spans; MarkdownIndex code_ranges + http(s) fast path in gmail/ids.rs; markdown::fenced_lines in gmail/sync/scan.rs; mask relation_grammar_for and new_template stamps). Zero SASE dependencies; Cargo.toml versions, Cargo.lock, CHANGELOG.md, and crates/ unchanged from 0fd86da8. Production sources at 59eb46b5; test lock fix at ad825fff; memory/decision publication at 050bd1a0. Non-epic commits since base 0fd86da8 (8dd9c34d, fd2daf4f) were audited and reconciled.

bob agents requests v2 (schema_version: 2) covers collection, --task, --note/--line, --image-index, and JSON errors; all other bob agents verbs stay at schema_version: 1. sase_block states: absent, present, invalid. Diagnostic codes: unclosed_sase_block, duplicate_sase_block, ambiguous_sase_block_indent. Exact UTF-8 + sha256: payload hash rule: strip only structural indentation up to content column and a single framing newline before the closer; never trim or normalize. Digest framing is \0bob:sase-blocks:v2\0 + raw fence bytes + revision mixed into both digest and intent_digest. Bind tag consumption preserves exact recipe bytes. Signed-agent writes refuse with agent_request_refused.

Sample v2 sase_block verified on the shared example:
{"state":"present","line":10,"revision":"sha256:9fb73913068dab1136df9cb445255ed56e2fe810fc88dfa0cc409ef97bd7b098","text":"+demo %m:@xlarge #plan\nCheck {{ bead_id }} against this example.\n\n- [ ] #task Literal example #agent ^trap","diagnostics":[]}

Shared fixture/vector paths: tests/fixtures/task_anatomy/vectors.json (TA13, TA25–TA30), tests/fixtures/task_reqs/vectors.json (RQ6, RQ29–RQ31), tests/fixtures/task_reqs/layout.json (RL76–RL86), tests/fixtures/task_reqs/writes.json (RW100–RW108), tests/fixtures/req_instants/vectors.json (RF2), tests/fixtures/capture_sase/parse.json.

Grammar 52 (GRAMMAR_REVISION = 52, schema_version: 1) examples: %sase:, child ```sase fence, %sase!, optional %o:agent, sase_block_payload + sase_payload_source, dry-run existing_sase_block + inferred_route.

Published Bob CLI memory records (050bd1a0): glossary:sase-block, decisions:task-owned-sase-blocks, decisions:capture-edits-sase-blocks, superseded-in-part on decisions:task-block-anatomy and decisions:capture-tags-existing-tasks.

Verification and latency:
- Paired arm64 Mac + x86_64 Athena release A/B (0fd86da8 → 59eb46b5, n=60/lane): Mac max menu 18.353/50 ms, post-commit 8.532/25 ms, preview 53.177/150 ms, zero pooled regressions > 20%. Athena rewrite-alias pooled repeat +7.7% / overall +12.9%.
- This-turn isolation landing: focused lib tests 8 passed (gmail ids scanner, scan.rs tab-sase, capture_parse opacity); CLI capture::sase_blocks 8 passed; gmail_shell link_dry_run_skips_gmail_urls_inside_sase_fences + link_leaves_code_urls_untouched 2 passed; just check exit 0 (fmt, workspace Clippy, all workspace test suites); just docs-check all implemented gates passed (449 pytest passed, 1 skipped; 1 pre-existing lint warning plugin-apis.md over budget; lychee PNG fragment skips, 0 errors). git diff --check 0fd86da8..HEAD clean. git diff --stat 0fd86da8..HEAD -- Cargo.toml Cargo.lock CHANGELOG.md crates/ empty.

Follow-up already recorded: flake bead dev-14; DISCOVERED ISSUE on legend epic dev-z for 9 bob-plugins vector mirrors (dev-z.4); +1 on dev-u for GIT_EDITOR=false rebase abort.

[2026-12-20T19:06:33Z · dev-z.3.1.land] Phase 3 verified by the dev-z.3.1 lander when delegated parent close rolled this phase up. All of the scope is covered in sase-bob:
- BobClient reads agents requests v1 and v2 and fails closed on a missing sase_block, a tampered revision, or version 0 or 3+. There is now a genuine recorded v2 fixture.
- Beads carry optional sase_block and sase_block_digest fields, which must pair exactly.
- analyze_sase_block runs in two passes before qualify_exposure. It resolves +project overrides and dynamic output stores, and uses fail-closed VisibilityResolver.for_stores.
- A planning swarm requires both plan and research modes and is sized large.
- $(...) blocks always get an individual human gate under both launch authorities and never a grant.
- Exact vault and bead block digests, plus derived facts, are rechecked at gate launch, approved-grant admission, redo, and claim recovery. Drift holds as changed or returns a reservation_changed conflict.
- The #agent_plan and #agent_research dual-read fallbacks remain, and refuse when combined with a block.
Evidence on sase-bob base 0b03780: sase tool run check passed with 1551 tests and 90.72% coverage. Real-binary just e2e passed 72 nodes with 6 skipped. Its one failure is the bob-cli-11d snapshot-leaf privacy node, which also fails on clean 0b03780. On the current base aa39db5 this landing adds no failures; the 42 red unit tests there come from upstream bob-cli-11d.6 and .7. Real block and claim E2E pass on aa39db5. Details are in the dev-z.3.1 close note. The containing legend dev-z is left to its waiting land agent.

## Dependencies

- **Depends on:** [dev-z.1](dev-z.1.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.2](dev-z.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.4](dev-z.4.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [dev-z.5](dev-z.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) | [dev-z.3](dev-z.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Check phase progress for dev-z vs bob-cli-11d conflict analysis | 2 |
| read-by | [agent:dev-z.1.1.11.land][2] | Need dev-z.3 scope for recording analyzer interface and revisions handoff | 1 |
| read-by | [agent:dev-z.2.1.land--code][3] | Confirm the stored handoff note has the exact v2 sase_block sample | 3 |
| read-by | [agent:dev-z.3.1.land][4] | Need the parent phase scope and notes | 2 |
| read-by | [agent:dev-z.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.1.land.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
