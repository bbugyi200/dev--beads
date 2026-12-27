# Bead: dev-29.1.3 — Show section parts on every sase surface

[Bead Pages](../README.md) / [dev-29.1](dev-29.1.md) / dev-29.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-29--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-29.md) · **Assignee:** `dev-29.1.3` · **Size:** medium
**Created:** 2026-12-26 13:35:03 EST · **Closed:** 2026-12-26 21:12:33 EST
**Plan:** [202612/drawer\_sections.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/drawer_sections.md)

## Description

sase-surfaces: in sase, carry parts through bead JSON, the bead CLI, the TUI rail and clan card, the Markdown surfaces, bead pages, and gate previews, with docs and PNG goldens.

## Notes

[2026-12-27T02:11:36Z · dev-29.1.3] PROPOSED FOLLOW-UP: corroborate dev-w — test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads also fails when run alone (312 Agent objects left, expected 0), both in the phase checkout and on a clean export of sase master 5c58809732, so on apollo it is a consistent failure and not only a flake under load.

[2026-12-27T02:11:42Z · dev-29.1.3] PROPOSED FOLLOW-UP: corroborate dev-t — test_publication_without_target_warns_but_keeps_primary_successful fails the same way on a clean export of sase master 5c58809732 at a 95-character path; the 80-column wrap splits the checkout path in the warning.

[2026-12-27T02:11:47Z · dev-29.1.3] PROPOSED FOLLOW-UP: two sase tests failed in the full check run a473c79b529a63389546079354eb6590 and passed when rerun alone on the same tree: tests/tool/test_admission.py::test_admitted_run_executes_its_child_once (sase tool failures lists dev-12 as its owner, but dev-12 is about SUN_LEN sockets, so that attribution looks wrong) and tests/ace/tui/widgets/test_prompt_input_bar_detach.py. Neither touches section code.

[2026-12-27T02:11:52Z · dev-29.1.3] PROPOSED FOLLOW-UP: 137 tests in six sase files fail, instead of skipping or explaining themselves, when .venv/bin/sase-macro-lsp is missing, which happens when the venv is set up from a SASE_CORE_WHEEL without the LSP binary. After installing the CI-built binary the same files gave 144 passed.

[2026-12-27T02:12:33Z · dev-29.1.3] Section parts now show on every sase surface: bead JSON (full/json search through Python, compact stays on the fast path), CLI, TUI rail and clan card, Markdown, bead pages, and TaskTriage/BeadSnooze previews (new layout, then the exact old flat one), plus schema, docs and 5 goldens. Verified on sase master 5c58809732 with core 127297fd: 6844 passed / 10 skipped across the bead, task type, gate, config and section suites; mypy, ruff, symvision, format and docs gates pass; targeted fix-tui-screenshots --check clean; all 5 changed PNGs viewed. NOT green: sase tool run check a473c79b529a63389546079354eb6590 (older base 667e4b5f02) exited 1 with 141 failures and was not rerun in full. 137 were a missing sase-macro-lsp binary and pass once it is installed; 2 pass alone; 2 also fail on a clean export of master (tracked by dev-w and dev-t). See notes.

## Dependencies

- **Depends on:** [dev-29.1.1](dev-29.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [dev-29.1.4](dev-29.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-29.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.3/README.md) | [dev-29.1.3](dev-29.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-29.1.3][1] | Confirm the follow-up notes landed before closing | 4 |
| read-by | [agent:dev-29.1.4][2] | Need what the surfaces phase landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.3/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-29.1.4/README.md

<!-- sase:referenced-by:end -->
