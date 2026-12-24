# Bead: dev-1t.1.2 — Inert renderer options for long plans

[Bead Pages](../README.md) / [dev-1t.1](dev-1t.1.md) / dev-1t.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.dev-1t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.research.dev-1t.plan.md) · **Assignee:** `dev-1t.1.2` · **Size:** medium
**Created:** 2026-12-23 15:30:25 EST · **Closed:** 2026-12-23 18:22:50 EST
**Plan:** [202612/obsidian\_plan\_reader.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/obsidian_plan_reader.md)

## Description

renderer: Add opt-in tables, callouts, joined paragraphs, and the two text-loss fixes to the existing inert Markdown renderer, leaving note snapshots unchanged by default.

## Notes

[2026-12-23T20:45:20Z · dev-1t.1.2] No code written yet. sase repo open gh:bobs-org/bob-plugins is refused by the free-space guard on apollo (17.6 GB free, 21.5 GB required). About 12 GB is live cargo output from three running bob-cli agents (ws11, ws14, ws18), so nothing was deleted. Waiting on a monitor for free space, then continuing.

[2026-12-23T23:22:07Z · dev-1t.1.2--1] API for the reader phase (bob-ledger-tools 1.204.0, new fragment 241tqaa-plugin-inert-document.js):
- snapshotInertDocument(doc, markdown, { className, properties }) returns { page, headings }. It turns on all document options. Pass properties: false to leave out the collapsed raw properties. headings is [{ level, text, el }] for the outline, without headings inside quotes.
- snapshotInertMarkDecisions(page, values) marks each decision passage in place, with values as { id: true | false | choice key }. A passage gets is-selected or is-unselected plus the word "selected" or "not selected". An id without a value stays unmarked, and null clears all marks.
- The options are join, tables, callouts, keepText, and neutral, all off by default in snapshotInertRender. The note version sheet passes none.
- Links and embeds show their target as page text, not in a title attribute, because plan text must stay out of attributes. The only plan text in attributes is data-decision and data-branch.
- Base styles for tables, callouts, and nesting are in styles.css under .bob-snapshot-inert-document. Each table box has tabindex 0 so the keyboard can scroll it.

[2026-12-23T23:22:13Z · dev-1t.1.2--1] Checks against 1,159 locally stored plans (counts only): default output is byte-identical before and after. In document mode, 0 plans lose a visible character compared with a CommonMark parser; 6 differ only in table marks, because CommonMark does not read those tables. 1,002 tables drawn, 0 left as raw text. All 1,482 decision branches match SASE's own plan_validate; 70 more callouts open a list item, which SASE does not read, and are drawn and marked the same way. Median render 1 ms, highest 13 to 88 ms depending on machine load.
Tests: build, docs:gen, and validate pass. test:unit passed 14,219 of 14,255 with 35 skipped and 1 failure; test:perf failed 5 of 65 at a load average of about 35. The unit failure and the same perf files also fail on the clean base 194bc0bb. docs:check did not complete: it timed out twice waiting for a compile slot to build bob-cli. Screenshots of a synthetic plan were checked in light, dark, forced colors, and 380px width, not in Obsidian itself.

[2026-12-23T23:22:19Z · dev-1t.1.2--1] PROPOSED FOLLOW-UP: bob-plugins: test-task-status-cycler-today-links "a pane that opens before the vault write takes the edit itself" flakes under load. It failed 37 of 60 runs with 14 in parallel on clean 194bc0bb, and 0 of 8 when run alone.

[2026-12-23T23:22:24Z · dev-1t.1.2--1] PROPOSED FOLLOW-UP: sase-core: plan validation ignores a decision callout that opens a list item ("- > [!decision] id = key"). An unknown id there raises no decision-branch-unknown, while the same header on its own line does. 70 such callouts exist in 1,159 stored plans. parse_decision_callouts only accepts lines that start with ">".

[2026-12-23T23:22:31Z · dev-1t.1.2--1] PROPOSED FOLLOW-UP: bob-plugins: some test files are missing from the package.json test lists, so npm test never runs them: test-ledger-tools-record-sheet-beats, test-ledger-tools-universal-snapshots-landing, and test-ledger-tools-fakenode-inspect-child (the last may be a helper). All three pass today. This phase added the also missing test-ledger-tools-snapshot-version-sheet. A check that every test file is listed would prevent this.

[2026-12-23T23:22:39Z · dev-1t.1.2--1] PROPOSED FOLLOW-UP: bob-plugins: CPU-budget perf tests fail on a busy machine and on clean 194bc0bb: api.taskLinks typed keystrokes (already tracked by dev-19), synthetic editor updates, expanded editor workload, and the 8,000-file nav tree index. Seen on apollo at load averages of 24 to 36 on 16 cores.

[2026-12-23T23:22:50Z · dev-1t.1.2--1] Renderer options landed in bob-ledger-tools 1.204.0 and synced. Default output is byte-identical on the fixtures and 1,159 stored plans; document mode loses no visible character and matches all 1,482 SASE decision branches. build, docs:gen, and validate pass; the one unit failure and the perf-budget failures also occur on the clean base.

## Dependencies

- **Blocks:** [dev-1t.1.4](dev-1t.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-1t.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-1t.1.2.md) | [dev-1t.1.2](dev-1t.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1t.1.2--1][1] | Check for changes before closing | 2 |
| read-by | [agent:dev-1t.1.3][2] | Check whether the renderer phase landed before the final checks | 1 |
| read-by | [agent:dev-1t.1.4][3] | Need notes and outcomes from predecessor phases | 1 |
| read-by | [agent:dev-1t.1.5][4] | Need notes from earlier phases to know what landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-1t.1.2.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.3/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.4/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.5/README.md

<!-- sase:referenced-by:end -->
