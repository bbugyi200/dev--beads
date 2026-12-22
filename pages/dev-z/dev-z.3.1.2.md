# Bead: dev-z.3.1.2 — Add sase\_block static analysis, +project override, dynamic stores, and exposure checks

[Bead Pages](../README.md) / [dev-z.3.1](dev-z.3.1.md) / dev-z.3.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) · **Assignee:** `dev-z.3.1.2` · **Size:** medium
**Created:** 2026-12-20 06:52:54 EST · **Closed:** 2026-12-20 08:12:20 EST
**Plan:** [202612/sase\_bob\_bridge.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_bob_bridge.md)

## Description

sase-bob-static-analysis-and-routing: Add bob_sase.sase_block two-pass static analysis over analyze_sase_block before qualify_exposure, enforce dual-read exclusivity against #agent_plan/#agent_research, fail closed on invalid blocks or unknown/disabled/multi +project overrides, generalize VisibilityResolver for dynamic output_stores tuples, wire derived mode/size/stores/cmdsub flags through scan, intake, commands (scan/preview), and claim, and add full unit test coverage.

## Notes

[2026-12-20T13:12:13Z · dev-z.3.1.2] PROPOSED FOLLOW-UP: plan-spec sase-bob .venv (SASE_PYTHON_PATH + SASE_RUST_CORE_PATH only) lacks sase-research-artifacts, so 5 pre-existing research-mode unit tests fail there without it; install from the local checkout (uv pip install --no-deps -e ~/projects/github/sase-org/sase-research-artifacts) to keep sase tool run check green

[2026-12-20T13:12:20Z · dev-z.3.1.2] Phase dev-z.3.1.2 done and verified: new bob_sase.sase_block two-pass analysis (dual-read guard, fail-closed invalid/override/semantic checks, derived mode/size/stores/cmdsub), VisibilityResolver.for_stores with mode delegation, shared classify path through scan/intake/commands/claim with invalid-block and +project-mismatch refusals. sase tool run check green: 1410 passed, 77 skipped, coverage 90.36%; ruff and mypy --strict clean. New tests: test_sase_block.py (31), plus scan/intake/claim/preview additions.

## Dependencies

- **Depends on:** [dev-z.3.1.1](dev-z.3.1.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [dev-z.3.1.3](dev-z.3.1.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md) | [dev-z.3.1.2](dev-z.3.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.3.1.1][1] | See sibling scope | 1 |
| read-by | [agent:dev-z.3.1.2][2] | Need the phase scope and design file | 4 |
| read-by | [agent:dev-z.3.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][4] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.1.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
