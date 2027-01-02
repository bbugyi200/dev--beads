# Bead: dev-66.1.5 — Jobs and researchers

[Bead Pages](../README.md) / [dev-66.1](dev-66.1.md) / dev-66.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.5` · **Size:** small
**Created:** 2027-01-01 14:21:07 EST · **Closed:** 2027-01-02 02:28:59 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

## Description

jobs: give job_level to agents that a job proposes and to reviewed standing runs, and give the research macros the researcher role.

## Notes

[2027-01-02T07:28:41Z · dev-66.1.5--1] PROPOSED FOLLOW-UP: update sase-research-artifacts test_conflicting_blocks_are_refused for sase-core 75afad7c — tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved] fails on clean base ad656da against sase-core 2b883253 because sase-core now emits "[user_identity_directive] SASE manages agent identities. Remove identity directives from the SASE block." instead of matching "reserved".

[2027-01-02T07:28:48Z · dev-66.1.5--1] PROPOSED FOLLOW-UP: scope sase pytest system temp leakage guard against concurrent machine runs — during full sase tool run check (run 27847a66b4fdc2f163fda2ba4cad5a7f; 41492 passed, 18 skipped, 0 test failures), the post-session temp-leak guard exited 1 because an unrelated concurrent agent created /home/bryan/.cache/sase/tmp/bob-cli-1by13-check.

[2027-01-02T07:28:59Z · dev-66.1.5--1] Implemented phase jobs across sase and sase-research-artifacts: job-proposed launches save urgency.job_level with urgency_source='job' (prompt %u wins while retaining job source; Bob tasks dispatched by jobs do not inherit chop env and stay at worker default_level), reviewed standing-task recipes prepend %u:<job_level> unless a %u directive is active, and every non-planner research_swarm segment plus the six solo research macros carry %role:researcher (leaving the planner segment and #research/plan unchanged). Verified: sase 'sase tool run check' (27847a66b4fdc2f163fda2ba4cad5a7f) passed all fmt/lint/mypy/SASE-validation/docs gates and 41492/41492 pytest tests (18 skipped, 0 failed; all 18 tests in tests/test_urgency_jobs.py passed; exit 1 was solely a concurrent-run temp-leak guard entry bob-cli-1by13-check in shared /home/bryan/.cache/sase/tmp); sase-research-artifacts 'sase tool run check' (96fd7452bf453fd5bc3e4350cc599654) passed ruff, mypy, and 241/242 pytest tests including all 9/9 tests in tests/test_researcher_role.py with 0 skipped (the 1 failure is pre-existing clean-base test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved] against sase-core 75afad7c). Both unrelated findings recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [dev-66.1.2](dev-66.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.8](dev-66.1.8.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.5](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.5.md) | [dev-66.1.5](dev-66.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.4][1] | See what the jobs phase needs from the launch value | 1 |
| read-by | [agent:dev-66.1.5--1][2] | Verify phase scope, notes, and epic decisions after monitor completion | 1 |
| read-by | [agent:dev-66.1.6][3] | See sibling phase state and notes | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.4/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.1.5.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
