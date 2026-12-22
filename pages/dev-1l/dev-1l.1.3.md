# Bead: dev-1l.1.3 — Keep resumable launches Queued in Bob

[Bead Pages](../README.md) / [dev-1l.1](dev-1l.1.md) / dev-1l.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1l](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1l.md) · **Assignee:** `dev-1l.1.3` · **Size:** small
**Created:** 2026-12-22 00:04:22 EST · **Closed:** 2026-12-22 02:25:08 EST
**Plan:** [202612/resume\_interrupted\_launch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/resume_interrupted_launch.md)

## Description

bridge: make sase-bob harvest show Queued while the host will resume a launch, and keep the alert for real uncertainty.

## Notes

[2026-12-22T07:24:49Z · dev-1l.1.3] PROPOSED FOLLOW-UP: sase-bob: four gateway e2e tests fail while pairing with KeyError "token" — tests/e2e/real_sase_gateway.py:179 (pair) expects a "token" key in the saved device credential, and it is absent with current bob-plugins and sase_gateway. Affected: test_gateway_five_safety_cases_live, test_gateway_mobile_fallback_on_real_bob_note, test_gateway_round_trip_plan_custom_and_question, test_gateway_zero_credentials_sentinel_sweep. Same failure with the dev-1l.1.3 change stashed. No existing task bead found.

[2026-12-22T07:24:53Z · dev-1l.1.3] PROPOSED FOLLOW-UP: sase-bob: tests/e2e/test_crash_suite.py::test_two_writers_refuse_then_busy fails every time — a tick on a host that is not the writer returns outcome "ok" where the test expects "refused" / not_writer. Same failure in three of three runs on the clean tree at 8241452. Cause not investigated; f7aca8a (route requests by owning machine) is a candidate. No existing task bead found.

[2026-12-22T07:24:57Z · dev-1l.1.3] For the land agent:
- Two choices go beyond the plan table. (1) When core retires a preparing reservation, for example because the bead closed, harvest writes nothing and sends no alert, because TaskTriage releases it on its next pass. (2) If core called the launch resumable at the start of a harvest and the submit marker appears during that same harvest, Bob keeps Queued for that one pass. Otherwise a checkout slower than 60 seconds could cause a false alert.
- The incident replay is test_real_bindings_restart_mid_launch_resumes_once_without_an_alert in tests/test_grant_harvest.py. It runs the host admission pass itself, SIGKILLs a real child process, and uses the real journal and proc store. Only the checkout and the worker are simulated.
- That file now needs a sase and sase-core that include the two earlier phases. sase-bob CI builds both from master, so those commits must be pushed first.
- To run it: just install-venv with SASE_PYTHON_PATH and SASE_RUST_CORE_PATH set. The release build of the binding took about 17 minutes here.

[2026-12-22T07:25:08Z · dev-1l.1.3] sase-bob harvest now follows the core decision for a reservation still marked preparing: Queued while the host will resume it, Held with the core reason for a pause or blocker, and one launch-unproven alert once the core window ends. With no decision, or on an older host, the 60-second grace still applies. Verified against sase 4496227350 and sase-core 60b9df0f built from source. Lint, format and mypy pass. All 73 tests in tests/test_grant_harvest.py pass, including the incident replay (one submit, one daily debit, no alert, Queued then Running) and the window expiring into exactly one alert; the behaviour tests fail against the old harvest code. Full unit run on the final tree: 1806 passed, 14 failed. sase tool run check (ToolRun 00dfcdc5fe1746a90b63f191b3d35088) exits 1 because of those 14 failures and total coverage of 89.33% against a 90% gate. The same 14 fail on the clean tree and are tracked by dev-1m and dev-1n; the last main CI run was also red, with 89.10% coverage. The e2e suite passes, including the lost-acknowledgement scenario, except five tests that fail the same way without this change: one crash-suite test and four gateway tests, recorded as follow-up notes. The host finalizer commits the sase-bob change when this turn ends.

## Dependencies

- **Depends on:** [dev-1l.1.2](dev-1l.1.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1l.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.3/README.md) | [dev-1l.1.3](dev-1l.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1l.1.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.3/README.md

<!-- sase:referenced-by:end -->
