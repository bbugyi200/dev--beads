# Bead: dev-2z.1.5 — The same words inside the task text (sase-bob)

[Bead Pages](../README.md) / [dev-2z.1](dev-2z.1.md) / dev-2z.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.5` · **Size:** medium
**Created:** 2026-12-27 22:19:03 EST · **Closed:** 2026-12-29 02:41:46 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

## Description

words: add `(report in <project> · research:<path>)` after a confirmed report's link in the Bob Task text, teach the live-update comparison to ignore those words, and raise the renderer version so that no running agent is interrupted by the change.

## Notes

[2026-12-29T07:41:31Z · dev-2z.1.5] PROPOSED FOLLOW-UP: uv cache on apollo holds a broken sase-core-rs 0.47.4 wheel — every cached install lacked sase_core_rs.abi3.so, so "import sase_core_rs" fails with a circular-import error; "uv pip install --no-cache --reinstall sase-core-rs==0.47.4" fixes one environment. Cause unknown; clearing that one cache entry should be enough.

[2026-12-29T07:41:36Z · dev-2z.1.5] Scope notes for the land agent: the bead title leaves the report words out, because it is cut at 160 characters and could end inside a path. Copied tasks and inherited instructions keep their links as before. Known limit, documented: an aliased link that switches to the same path in another project is not seen as an edit. The 31 test_attach/cancel/lane/sase_api/tick failures seen with the published sase-core-rs 0.47.4 also happen on clean main, and all pass with source sase-core.

[2026-12-29T07:41:46Z · dev-2z.1.5] In sase-bob: a confirmed report's link in the Bob Task text now says (report in <project> · research:<path>), with the report's title in place of a bare note name. The comparison ignores those words in every mix, while another report still counts. RENDERER_VERSION is 3; a version 2 bead gets the text and no note. A link typed while the agent works gives exactly one note, ending with the reading rule when the draft lacked it, also after a crash, and the late-link check stays quiet afterwards. Verified: sase tool run check passed on the final tree with source SASE, sase-core and the research provider; 22 e2e tests (linked tasks, live updates, questions, mail) passed with a debug bob built from current bob-cli; breaking four behaviours on purpose made the new tests fail. No epic symbols.

## Dependencies

- **Depends on:** [dev-2z.1.4](dev-2z.1.4.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [dev-2z.1.6](dev-2z.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.5/README.md) | [dev-2z.1.5](dev-2z.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2z.1.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-2z.1.6][2] | Check landed commit and notes for rollout verification | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.5/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.6.md

<!-- sase:referenced-by:end -->
