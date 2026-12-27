# Bead: dev-29.1 — Give every task drawer its own section in Bob task beads

[Bead Pages](../README.md) / [dev-29](README.md) / dev-29.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-29.md) · **Assignee:** `dev-29.1.land`
**Created:** 2026-12-26 13:35:03 EST · **Closed:** 2026-12-27 02:59:39 EST
**Plan:** [202612/drawer\_sections.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/drawer_sections.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/drawer_sections.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/drawer_sections.md

<!-- sase:links:end -->

## Description

Every drawer on a Bob task reads as a section of its own, beside Requirements, on every surface that shows the bead, and JSON readers get the same sections as data.

## Notes

[2026-12-27T04:24:15Z · dev-29.1.land] Landing audit and follow-up outcomes (all eight PROPOSED FOLLOW-UP notes, no NO COMMIT entries). dev-29.1.1 #1 → dev-2g for Apollo stable 1.95.0. dev-29.1.2 #1 and dev-29.1.4 #1 → one +1 each on dev-15 (provider), dev-1m (seven redo assertions), dev-1n (six macro tests). These two reports duplicate one another. dev-29.1.3 #1 and #2 → +1 on dev-w and dev-t, both reproduced at 002968c3c0. Its #3 → dev-2h for the timing assertion and dev-2i for the compositor race. Both passed serially, and neither is dev-12, which is about Rust socket lengths. Its #4 → dev-2k for the missing companion LSP after wheel setup. I saw the same explicit failure and a pass with the binary. dev-29.1.4 #2 → dev-2j for the plugin wheel option. Additional landing finding → dev-2l for test_handoff failing without bob on PATH, isolated separately from dev-15. All six new tasks are ready. No proposals declined. None was caused by this epic or by the other active epic dev-2c.1.

[2026-12-27T04:24:20Z · dev-29.1.land] Remaining epic work, reproduced in a clean source pairing of sase-bob efe2bbc, sase 002968c3c0, core cf51727f. Bob accepts backticks in a tilde fence info string. For Notes containing code with info chr(96) + x or x + chr(96) + y, MarkdownIt sees the following The Goal inside code. With info foo + three backticks + bar and a blank line before Notes: inside code, core invents a second Notes and parse_task returns None. Keep this on dev-29.1 for the landing tale. All four commits are on default branches, no competing implementation in later work. Core CI and SASE Master Gate passed. CI for the initial Bob change and its parent failed the same 90 nodes on Python 3.12. Local focused runs passed 214 SASE and 430 Bob tests including 6,000 seeded tasks. For the completed task from the screenshot, direct read-only Bob rows through render_task_mirror, core and MarkdownIt agree on Retired requirements, Notes (one line) and The Goal (two lines), with no bold drawer rows. The CLI mirror hit a BobCommandError in request_attachment, so this real example checks the text, not file export. No epic symbols found by the command or in the opened Justfiles. Parent dev-29 requires a return before close and rolls up with the delegated child.

[2026-12-27T07:59:39Z · dev-29.1.land--code] Phase and drift audit: all four phases are closed and their commits (sase-core 4f919d85, sase 73f7344c09, sase-bob eafaa87 and efe2bbc) are on their default branches. Later upstream work (machine restart, dispatch waits, gate copy keys, runner refactors) does not touch this feature. No epic symbols remain, by command and in the opened Justfiles.

Landing repair (this tale): code whose language holds backticks no longer hides The Goal or invents a second Notes. The core splitter and bob_sase.asks now weigh a possible inline span as a block and take the block only when it leaves strictly fewer fences unmatched. SASE writes such code with a tilde fence in headed Markdown, and gate validation accepts the current, the previous split and the flat layouts.

Regression results: real `bob agents requests` in a temporary vault, with sh, `x, x`y and foo```bar: mirror parts equal core JSON, Markdown shows Notes and The Goal and one code block with its language and body, and an edit gives one note that names The Goal. The 6,000 seeded tasks, inline span tests, version 1 digest and 429 focused sase-bob tests pass. The retained split and flat layouts match the pre-fix installed SASE on 8,000 generated texts. Real mirror, live and privacy e2e proofs pass.

Gates:
- sase-core: `sase tool run check` passed on the installed 1.100.0 toolchain (run 0b318169). On Apollo's default 1.95.0 it stops in Clippy at the two sites of dev-2g.
- sase: every lint and validation stage passed; the scoped tests gave 16,625 passed and 1 failed (run 22cec2f6). That one is dev-w and fails 3 of 3 times on the unchanged tree too.
- sase-bob: lint and types passed; the tests gave 3,330 passed and 95 failed or errored (run b35d828a). The same 95 fail on unchanged efe2bbc. With the research provider and an empty home 88 of them pass, and the other 7 are dev-1m.

Follow-up triage (epic note 1): phase 1 led to dev-2g (Rust). Phases 2 and 4 corroborated dev-15, dev-1m and dev-1n once each. Phase 3 corroborated dev-w and dev-t and led to dev-2h and dev-2i (two flakes, unrelated to dev-12) and dev-2k (missing language server). Phase 4 also led to dev-2j (wheel setup). The landing audit filed dev-2l for the independent handoff test. No proposals were declined, and no phase ended without a commit.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-29.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-29.1.land.md) | [dev-29.1](dev-29.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@0b99ab1`](https://github.com/bbugyi200/dev--plans/commit/0b99ab1c476798c4512e282cb40af4f5b984ab18) | docs(plans): mark the drawer sections epic as done | [dev-29.1](dev-29.1.md) | 2026-12-27 03:03:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-29.1.1][1] | Need epic decisions and notes | 1 |
| read-by | [agent:dev-29.1.2][2] | Need epic DECISIONS and sibling phase status | 1 |
| read-by | [agent:dev-29.1.3][3] | Need epic decisions and notes | 1 |
| read-by | [agent:dev-29.1.4][4] | Need epic DECISIONS and notes | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.4/README.md

<!-- sase:referenced-by:end -->
