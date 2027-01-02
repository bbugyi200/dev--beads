# Bead: dev-4y.1.1 — sase bob stats counts Bob beads by day

[Bead Pages](../README.md) / [dev-4y.1](dev-4y.1.md) / dev-4y.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4y.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4y.plan.md) · **Assignee:** `dev-4y.1.1` · **Size:** small
**Created:** 2026-12-31 14:18:17 EST · **Closed:** 2026-12-31 16:58:38 EST
**Plan:** [202612/bob\_daily\_numbers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bob_daily_numbers.md)

## Description

bead-counts: add the read-only `sase bob stats` command to sase-bob, which counts Bob beads opened and closed on a local day across every enabled project and says when a project could not be read.

## Notes

[2026-12-31T21:58:24Z · dev-4y.1.1] PROPOSED FOLLOW-UP: sase-bob dependency floor is stale — a fresh .venv with no SASE_PYTHON_PATH installs PyPI sase 0.20.0, where `just check` fails on untouched code (10 mypy errors in sase_api.py; test_cli doctor and test_entry_points failures). It passes against sase master + sase-core-rs 0.49.0, which is what CI builds.

[2026-12-31T21:58:29Z · dev-4y.1.1] For turn-on (dev-4y.1.5): `sase bob stats` takes 15-26 s per call on apollo, not the ~5 s the research measured, because it refreshes 10 bead stores one after another. That is inside the 120 s source timeout, but count it in the backfill and nightly catch-up time (about 20 s per day from 2026-12-16).

[2026-12-31T21:58:38Z · dev-4y.1.1] Added read-only `sase bob stats [-r DAY[..DAY]] [-f text|json]` in sase-bob with docs/commands.md and README updates. Verified: `sase tool run check` passed (4930 passed, 200 skipped, coverage 93%, ruff and mypy clean) against sase master. Tests cover local midnight, both DST days, reopened and canceled closes, a never-used store, a missing clone, a failed refresh and one bad project. Live on apollo: 11 projects read, status complete; 2026-12-30 gave 38 opened and 52 closed, matching a separate count from `sase bead list -T bob`.

## Dependencies

- **Blocks:** [dev-4y.1.5](dev-4y.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.dev-4y.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.1/README.md) | [dev-4y.1.1](dev-4y.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4y.1.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.apollo.dev-4y.1.1/README.md

<!-- sase:referenced-by:end -->
