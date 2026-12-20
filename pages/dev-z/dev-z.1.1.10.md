# Bead: dev-z.1.1.10 — Connect declared swarms to task preflight and launch

[Bead Pages](../README.md) / [dev-z.1.1](dev-z.1.1.md) / dev-z.1.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) · **Assignee:** `dev-z.1.1.10` · **Size:** medium
**Created:** 2026-12-19 16:01:28 EST · **Closed:** 2026-12-19 20:51:27 EST
**Plan:** [202612/task\_block\_dispatch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/task_block_dispatch.md)

## Description

swarm-launch: Compile task_dispatch calls by contract, preserve authoritative ownership through selection and rollback, and verify the real plugin with the pinned host alongside legacy research.

## Notes

[2026-12-20T01:50:33Z · dev-z.1.1.10] PROPOSED FOLLOW-UP: sase-core analyze_sase_block call extent disagrees with the Python macro grammar for multi-line `::`/`: ` payloads — `#research_swarm:: Compare, x ]] (y)\nmore lines` ends at the first line in the Rust analyzer but the engine (`find_double_colon_text_end`/`find_shorthand_text_end`) binds every continuation line; sase.bead.work_sase_swarm fails closed ("analyzer and macro grammar disagree about the call extent") so multi-line framing is refused until the Rust framing extent matches the Python grammar.

[2026-12-20T01:51:15Z · dev-z.1.1.10] Implemented declared-swarm launch: sase.bead.work_sase_swarm compiles a task_dispatch call by contract (structural arg binding via the shared macro reference grammar and input binder, real task id in the bead slot, framing + fenced literal brief in the prompt slot, read-only expansion with generated provenance so $(...) never runs), validates every segment through parsed directives (concrete unique owners, one bead-bound lead, one clan declared by the lead, requested/unrequested linker and planner, no raw fan-out, %dispatch conflicts via scan_dispatch_directive, exactly one project prefix) and returns a ResearchPromptPlan, so sase bead work reuses existing selection, forced reuse, partial relaunch, preflight, checkpoint, relocation, rollback and result-count handling; only the lead gets SASE_BEAD_ID. Missing/stale contract, separate #plan, worker, %id/%clan and conflicting bead inputs refuse before any mutation. Verified (borrowed prebuilt venv + PYTHONPATH, no provisioned checkout venv so `sase tool run check` was NOT run): 33 new host tests (test_work_sase_swarm.py incl. differently named fixture, adversarial brief, rejection matrix, CLI dry-run/launch/partial-relaunch/rollback/zero-mutation), real-plugin host test (preview == launch segments, env), 6 plugin-repo tests against the pinned host, 102 passed across test_work_sase_swarm*/test_work_sase_block/test_cli_work_task/test_cli_work_research_task, 79 passed across other work-launch suites, ruff check+format on src/tests clean, mypy clean on all touched files. Epic-symbols: none for this phase.

[2026-12-20T01:51:27Z · dev-z.1.1.10] Declared swarms compile by task_dispatch contract and launch through the existing research selection/rollback flow; verified with 33 new host tests, real-plugin host and plugin-repo tests, 181 related passing tests, ruff and mypy clean. Full sase tool run check not run (no provisioned venv in this checkout).

## Dependencies

- **Depends on:** [dev-z.1.1.8](dev-z.1.1.8.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [dev-z.1.1.9](dev-z.1.1.9.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1.1.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.10/README.md) | [dev-z.1.1.10](dev-z.1.1.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.1.1.10][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-z.1.1.11.land][2] | Review parent epic dev-z.1.1 descendants before resumed landing | 1 |
| read-by | [agent:dev-z.1.1.9][3] | Understand downstream swarm-launch contract expectations | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.9/README.md

<!-- sase:referenced-by:end -->
