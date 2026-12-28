# Bead: dev-2z.1.1 — Read a report from any project (sase)

[Bead Pages](../README.md) / [dev-2z.1](dev-2z.1.md) / dev-2z.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.1` · **Size:** medium
**Created:** 2026-12-27 22:19:03 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

## Description

reader: add `-p/--project` to `sase artifact read`, `show`, `path`, and `open`; fall back to SASE's hidden sidecar clone when a document is missing; accept project names that leftover folders make ambiguous today; and audit reads of another project's report without publishing a link for them.

## Notes

[2026-12-28T03:48:19Z · dev-2z.1.1] PROPOSED FOLLOW-UP: Type-checking older sase tests explicitly finds 22 existing mypy errors outside the configured src gate — mypy --follow-imports=silent on the changed Python files reports the identical messages and counts with HEAD shadow files (11 in test_legend_proposal_gates.py, 5 in test_project_display_names.py, 4 in test_artifact_cli_open.py and 2 in test_artifact_cli_read.py). Changed source and the new integration test pass.

## Dependencies

- **Blocks:** [dev-2z.1.4](dev-2z.1.4.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.1.md) | [dev-2z.1.1](dev-2z.1.1.md) | 0 |
