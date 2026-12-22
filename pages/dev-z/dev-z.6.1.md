# Bead: dev-z.6.1 — Migrate open Bob delegations and retire the two legacy agent tags

[Bead Pages](../README.md) / [dev-z.6](dev-z.6.md) / dev-z.6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.land`
**Created:** 2026-12-21 07:31:51 EST · **Closed:** 2026-12-22 00:37:35 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/retire_bob_agent_tags.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md

<!-- sase:links:end -->

## Description

Review and apply the exact vault conversion without relaunching history. Accept only #agent for new requests, teach the recipe replacements for #agent_plan and #agent_research, and verify declarative dispatch end to end.

## Notes

[2026-12-21T21:38:14Z · dev-1g--esc_7c7d4920] DISCOVERED ISSUE: 13 sase-bob real-binary e2e cases fail on current sase master (b1f2fd86fd) because dev-z.6.1.6 (sase c36f70375d) deleted src/sase/bead/work_research.py while sase-bob tests/e2e/real_sase_research.py:838 still imports _research_clan_slug from it: "ModuleNotFoundError: No module named 'sase.bead.work_research'". Affected: every test_real_sase_research.py case (10) and every test_real_sase_capture.py case (3). Repro in sase-bob with source SASE + sase-core: BOB_E2E_BIN=<debug bob> SASE_PYTHON_PATH=<sase> SASE_RUST_CORE_PATH=<sase-core> just e2e tests/e2e/test_real_sase_research.py. Impact: the research delivery, refusal, and capture proofs that dev-z.6.1.10's synthetic dispatch matrix relies on cannot run, although shipped sase-bob src/ does not import the module. _exercise_work_research needs porting to the declared swarm dispatch. Found while verifying dev-1g; not caused by it (the other 72 e2e cases pass).

[2026-12-22T05:37:35Z · dev-z.6.1.land] Verified at sase-bob 4061216, bob-cli d68ca210 and 7b06d795, sase ea3c620809, sase-core 0cc838bc, sase-research-artifacts 6d1b34c, bob-plugins 58aabc22, chezmoi 4204f090.

PHASES: read all ten beads, their notes and the epic commits. Phase 1 needed no commit: its approved diff was empty. No child has a NO COMMIT note. Epic note #1 (13 research and capture e2e cases) is fixed by 4061216.

E2E (debug Bob d68ca210): every block, plan, research, capture, privacy, authority, claim, redo, route, mirror, completion and close case passes. Blocks, plan, research, capture, claim, redo and routes were rerun on sase ea3c620809, which split work_sase_block. Five cases fail and are stale tests from bob-cli-122: 4 gateway, 1 two-writers.
UNIT: sase-bob has 14 failures, all attributed below; ruff, format and mypy are clean. Focused Bob tests (agents, tags, blocks, capture parse, directives) and sase dispatch tests pass, including the real research plugin. sase-bob CI is red for these causes, and bob-cli CI had no completed green run on the heads I checked. I did not run the bob-plugins or Mac suites; Mac CI was green on 9700d631 and afc004b1.
TEACHING: at grammar 54 both old tags give retired_agent_tag with the right recipe and no rewrite, and both replacements parse clean.
LIVE (read-only): 0 requests, 0 retired, 0 warnings, intake on and not tripped, no retired tag in the catalog. The task_line_tags vectors match between bob-cli and bob-plugins.

INTEGRATION: reviewed commits since the epic started. Machine routing (requests schema 3, grammar 54) keeps the retired-tag refusal first. No code change was needed.

FOLLOW-UPS:
- .2 #1 research provider: dev-15 (+1).
- .5 #1 Mac A/B: done here. On athena ba5652bd is within 3% of its parent on all 7 lanes (464 interleaved rounds). On the Mac, installed d68ca21 against the pre-epic build has p50 within 14%; p95 is within 10% except parse-tag at +24%, on a loaded machine. ba5652bd itself was not built on the Mac: I stopped that build because the laptop was swapping.
- .6 #1 symvision URI pragmas: dev-10 (+1).
- .8 #1 and .9 #1 docs budgets: declined as new. bob-plugins 5b6fb996 trimmed the hotkeys page, and dev-b tracks the rest.
- .10 #1 gateway store and #2 two writers: caused by active epic bob-cli-122, noted there.
- .10 #3 stale hold reason and schema tests: new task dev-1m.
- .10 #4 macro tests read the real config: new task dev-1n.
- .10 #5 athena plugin lag: noted on bob-cli-122, extending 122.7 #4. Nothing deployed.
- Decision records still describe the old tags. Memory was out of scope, so dev-7 has a scope update.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md) | [dev-z.6.1](dev-z.6.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@b278d4d`](https://github.com/bbugyi200/dev--plans/commit/b278d4df49ed744b28c5e93e493f97583365d21a) | chore(plans): mark retire\_bob\_agent\_tags done after dev-z.6.1 landing | [dev-z.6.1](dev-z.6.1.md) | 2026-12-22 00:38:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1g--esc_7c7d4920][1] | Check whether this epic owns the work_research e2e breakage | 1 |
| read-by | [agent:dev-z.6.1.10][2] | Need epic decisions and predecessor evidence for the round-trip phase | 1 |
| read-by | [agent:dev-z.6.1.2][3] | Need epic DECISIONS and whether they authorize memory edits | 2 |
| read-by | [agent:dev-z.6.1.3][4] | Need parent epic scope and final decisions for the intake phase | 1 |
| read-by | [agent:dev-z.6.1.4][5] | Need DECISIONS field and notes from parent epic | 3 |
| read-by | [agent:dev-z.6.1.5][6] | Need the parent epic's final decisions before implementing this phase | 1 |
| read-by | [agent:dev-z.6.1.6][7] | need epic decisions and scope | 1 |
| read-by | [agent:dev-z.6.1.7][8] | Need parent epic DECISIONS and phase design | 2 |
| read-by | [agent:dev-z.6.1.8][9] | Need epic decisions and scope | 1 |
| read-by | [agent:dev-z.6.1.land][10] | Confirm the close and re-read the parent link | 2 |
| read-by | [agent:dev-z.land][11] | Need the child epic notes and close evidence | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.2/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.3/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.4/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.5/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.6/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.7/README.md
[9]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md
[10]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[11]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
