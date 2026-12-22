# Bead: dev-z.6.1.10 — Verify the deployed surfaces and the complete synthetic dispatch matrix

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.10` · **Size:** medium
**Created:** 2026-12-21 07:31:52 EST · **Closed:** 2026-12-21 22:12:05 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

round-trip: Run the joined acceptance and final read-only vault checks on the landed revisions. This is verification and evidence only, with no source commit expected.

## Notes

[2026-12-22T03:11:44Z · dev-z.6.1.10] PROPOSED FOLLOW-UP: sase-bob gateway e2e reads the old plugin credential store — 4 of 6 cases in tests/e2e/test_real_sase_gateway.py fail with KeyError token since bob-plugins ab73836a (bob-cli-122.9) moved pairings to a version 2 store. All 6 pass with plugins at ab73836a~1, and all 6 pass with current plugins when Gateway.plugin() reads store["gateways"][0] (tried in the checkout, then reverted).

[2026-12-22T03:11:48Z · dev-z.6.1.10] PROPOSED FOLLOW-UP: sase-bob tests/e2e/test_crash_suite.py::test_two_writers_refuse_then_busy still expects a foreign host to be refused with not_writer — stale since f7aca8a (bob-cli-122.3), fails on a clean f7aca8a tree and passes at a517c05 with Bob 3a27186. The safety property holds: the foreign tick reports outcome ok, foreign 1, reserved 0, rows_written 0, note bytes unchanged. A variant expecting ok, with one more settle for the owner (the foreign tick forgets the shared ledger observation), passes.

[2026-12-22T03:11:52Z · dev-z.6.1.10] PROPOSED FOLLOW-UP: 8 sase-bob unit tests are stale since 9d6a293 (dev-1j) — 7 test_redo_* cases in tests/test_reactions.py expect hold reason "changed" (now "task changed") and test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null expects ledger schema 11 (now 12). They pass at 12cbd17 and fail identically on clean a517c05 and f7aca8a, and in sase-bob CI on 5d5b64e5.

[2026-12-22T03:11:55Z · dev-z.6.1.10] PROPOSED FOLLOW-UP: sase-bob tests/test_macro_workflow.py reads the real ~/.config/sase config — on a host with dispatch enforcement on, 6 cases take the claim path and fail (agent_not_live / already_bound). Same 6 fail on clean 12cbd17, a517c05 and f7aca8a; all 12 pass with an empty HOME and XDG_CONFIG_HOME. Test isolation only, not a #bob macro defect.

[2026-12-22T03:11:59Z · dev-z.6.1.10] PROPOSED FOLLOW-UP: athena vault plugin copies lag bob-plugins 58aabc22 — a clean dry run would update block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys, bob-sase and bob-snippets. The deployed hotkeys bundle has the tag retirement but lacks f146a96b (prose-task Open/Closed scope). Extends bob-cli-122.7 follow-up #4. Not deployed here.

[2026-12-22T03:12:05Z · dev-z.6.1.10] Round-trip verified on the landed and deployed revisions.
REVISIONS: bob-cli 42dfd969 (installed on athena, apollo, Mac), sase-bob 5d5b64e5 plus this phase test fix, sase 09ca987b, sase-core 0cc838bc, sase-research-artifacts 6d1b34c, bob-plugins 58aabc22, chezmoi eb8dc99a, bob-mac-capture 9700d631 (macOS CI green per dev-z.6.1.9). Bob now speaks requests schema 3 and grammar 54 (bob-cli-122), not the schema 2 the plan names; the bridge pin matches.
SOURCE CHANGE: the plan expected none, but 13 research and capture e2e cases could not run (epic note #1). tests/e2e/real_sase_research.py no longer imports the deleted work_research module and asserts the clan contract directly; all 13 pass.
E2E (debug Bob, 87 cases, 0 skipped): 82 pass, including blocks, plan, research, capture, privacy, authority, claim, redo, routes and mirror. The other 5 are stale tests from bob-cli-122, recorded as follow-ups with passing variants.
UNIT: 1752 pass, 14 fail with causes recorded; ruff, format and mypy clean. sase tool run check is therefore red, as is sase-bob CI on 5d5b64e5. Bob: 10638 lib tests pass, 15 machine-ownership tests fail at 42dfd969 (upstream 6ba5590d says it repairs CI; not rerun here). bob-plugins: e2e:sase passes; unit has 1 failure, the bob-sase bundle ceiling already noted on bob-cli-122.9. test:perf was not run.
TRACE: 4 synthetic recipes are byte-identical through capture, capture-parse, two Obsidian fence readers and agents requests, with matching sha256 and bridge digests. The real compiler gives one planner with @xlarge kept, bead_id rendered, and cdx/cld/grk/gem/final/image/linker for the three-flag swarm. An unarmed recipe yields 0 requests.
RETIRED TAGS: 5 binds in mixed orders and 8 captures refused, captures teach the replacement, vault bytes unchanged, 0 agent notes.
LIVE (read-only): 0 requests, 0 tagged, 0 warnings, vault in sync with 0 conflicts, intake on, not tripped, last tick ok, doctor 0 errors. No machine lists a retired tag. Cutover gate from dev-z.6.1.1 was approved at 0 tasks, 0 files, 0 writes.
NOT CHECKED: live Mac app UI and its installed version.

## Dependencies

- **Depends on:** [dev-z.6.1.6](dev-z.6.1.6.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-z.6.1.8](dev-z.6.1.8.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [dev-z.6.1.9](dev-z.6.1.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md) | [dev-z.6.1.10](dev-z.6.1.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.6.1.10][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.6.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][3] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
