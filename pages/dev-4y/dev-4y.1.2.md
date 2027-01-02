# Bead: dev-4y.1.2 — Configurable collection into daily notes

[Bead Pages](../README.md) / [dev-4y.1](dev-4y.1.md) / dev-4y.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.plan.md) · **Assignee:** `dev-4y.1.2` · **Size:** medium
**Created:** 2026-12-31 14:18:17 EST · **Closed:** 2026-12-31 16:47:53 EST
**Plan:** [202612/bob\_daily\_numbers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md)

## Description

collect: add `stats.numbers` and `stats.collect` config, `bob stats collect`, the nightly step, and read-only property ownership to bob-cli, with the unknown-is-never-zero and fill-the-blanks rules.

## Notes

[2026-12-31T21:47:42Z · dev-4y.1.2] For the later phases: config loads into StatsConfig.numbers (numbers, host, sources, problems); each configured number is a normal frontmatter field metric, and collected ones carry parameters.collected_from in stats JSON. Bad entries give an invalid_number warning in reports and stop bob stats collect. Collect statuses: filled, replaced, unchanged, kept, blank, no_note (not counted as blank). too_late appears only in the nightly output, when a note arrives with the sync after the sources ran. docs/reference/configuration.md (5999) and docs/reference/json-outputs.md (6000) are at the 6000-word docs-check cap, so put new detail in docs/stats.md or trim first.

[2026-12-31T21:47:48Z · dev-4y.1.2] PROPOSED FOLLOW-UP: Split or trim docs/reference/json-outputs.md and docs/reference/configuration.md — both now sit at the 6000-word docs-check cap, so the next added row fails the lint.

[2026-12-31T21:47:53Z · dev-4y.1.2] Added stats.numbers/stats.collect config, bob stats collect, the nightly daily numbers step, and read-only ownership of collected properties in bob-cli, with docs. Verified: sase tool run check passed (run 2ae4afef281e031da68f9838109bd4ab: fmt, clippy, full test suite); bob-docs gen and every docs-check gate passed (two small wording edits to json-outputs.md came after lint; word count rechecked at 6000). Tests use temporary vaults only; the real vault and the real sase sources were not touched.

## Dependencies

- **Blocks:** [dev-4y.1.3](dev-4y.1.3.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-4y.1.5](dev-4y.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-4y.1.2](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.2/README.md) | [dev-4y.1.2](dev-4y.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4y.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4y.1.3--3][2] | Need what the previous phase landed and its notes | 1 |
| read-by | [agent:dev-54.1.5--1][3] | Need contract notes from prior phases | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.2/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.1.3.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-54.1.5.md

<!-- sase:referenced-by:end -->
