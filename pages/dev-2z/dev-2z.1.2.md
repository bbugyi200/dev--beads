# Bead: dev-2z.1.2 — Send each linked report's address (bob-cli)

[Bead Pages](../README.md) / [dev-2z.1](dev-2z.1.md) / dev-2z.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-2z.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.plan.md) · **Assignee:** `dev-2z.1.2` · **Size:** medium
**Created:** 2026-12-27 22:19:03 EST · **Closed:** 2026-12-27 23:36:22 EST
**Plan:** [202612/bob\_task\_report\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_task_report_links.md)

## Description

address: add an optional `report` object (title, captured, agent, repo) to every link target in `bob agents requests` that is an agent report's note or its reading task. The address comes from the saved source record. Additive JSON, no schema bump.

## Notes

[2026-12-28T04:36:22Z · dev-2z.1.2] Added optional report facts to inline and relation targets in bob-cli. Verified live, archived, and in-note reading tasks, ordinary mentions, article/paper exclusions, no embeds, privacy, silent missing/damaged/oversized catalog fallback (1 MiB), and stable digests. Six alternating warmed debug runs per build on the real vault with bob agents requests -s -f json had median 1.777 s before and 1.731 s after (-2.6%). All 38 requests were identical after removing 22 report objects, both digests unchanged, schema 4, no warnings. Kept list and targeted output. Traced schema 3 fixture with repeated links in -s, -t, and -n -l: each note and shared catalog opened once per warm query. sase tool run check 6adcffa3729a7d12896e29aac48e0766 passed (18,665 passed, 6 ignored). just docs-check passed (449 passed, 1 optional font test skipped). git diff --check clean. No epic symbols.

## Dependencies

- **Blocks:** [dev-2z.1.4](dev-2z.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-2z.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.2/README.md) | [dev-2z.1.2](dev-2z.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-2z.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-2z.1.6][2] | Check landed commit and notes for rollout verification | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-2z.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-2z.1.6.md

<!-- sase:referenced-by:end -->
