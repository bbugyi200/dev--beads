# Bead: dev-68.1.2 — Read canceled turns consistently across SASE

[Bead Pages](../README.md) / [dev-68.1](dev-68.1.md) / dev-68.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-68--review](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-68.md) · **Assignee:** `dev-68.1.2` · **Size:** medium
**Created:** 2027-01-01 19:19:20 EST · **Closed:** 2027-01-02 01:42:08 EST
**Plan:** [202701/canceled\_agent\_status.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/canceled_agent_status.md)

## Description

status: in sase, pin the new core, settle the killed step and its agent together, and teach the TUI, CLI, mobile and remote rows to read the label.

## Notes

[2027-01-02T06:41:53Z · dev-68.1.2] PROPOSED FOLLOW-UP: sase tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails in any checkout with a long path — the asserted path is wrapped or shortened in the captured output. It reproduces on the clean base at a long path and passes at a short one. Already proposed on dev-66.1.2 and dev-54.1.1.

[2027-01-02T06:41:58Z · dev-68.1.2] PROPOSED FOLLOW-UP: Agents tab joins workflow step rows to a parent by timestamp alone — when two projects each have a turn with the same timestamp, both parents list both projects' steps, so each step shows twice. The new canceled-step rule also matches the project file, so a cancellation never crosses projects, but the older join still does (see main_step in tests/_stopped_turn_helpers.py).

[2027-01-02T06:42:03Z · dev-68.1.2] For dev-68.1.3: read the header reason with shown_stop_reason(agent) from _session_turn_detail.py; compact rows load it on selection. Drop the dev-68.1.3(shown_stop_reason) --epic-symbol row in the sase Justfile once the header uses it. CANCELED is already dismissable, revertable and never unread; fork/resume is still off. A session row that mirrors a canceled member keeps its own earlier error fields, if it had any.

[2027-01-02T06:42:08Z · dev-68.1.2] Canceled turns read CANCELED, with no error, in the Agents tab (full, index, source-scan and delta loads, and after selecting the row or its step), sase agent list/show, mobile, editor, restart preview, wait rows and remote gates. Older stopped markers and skipped repeats read STOPPED; a kill without a stop request stays FAILED. Every row of the plan's case table has a marker-fixture test (tests/ace/tui/models/test_stopped_turn_loading.py, tests/test_stopped_turn_views.py). sase tool run check on the final tree, rebased on a3eba9043e: verdict no_new_failures, 76,686 passed, all lint stages green, 1 KNOWN failure that reproduces on the clean base (noted). The writers are not enabled yet; that is dev-68.1.3.

## Dependencies

- **Depends on:** [dev-68.1.1](dev-68.1.1.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-68.1.3](dev-68.1.3.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-68.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-68.1.2/README.md) | [dev-68.1.2](dev-68.1.2.md) | 0 |
