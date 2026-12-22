# Bead: dev-1l.1.1 — Record submit progress and admit resumable reservations

[Bead Pages](../README.md) / [dev-1l.1](dev-1l.1.md) / dev-1l.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1l](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1l.md) · **Assignee:** `dev-1l.1.1` · **Size:** medium
**Created:** 2026-12-22 00:04:22 EST · **Closed:** 2026-12-22 00:39:37 EST
**Plan:** [202612/resume\_interrupted\_launch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/resume_interrupted_launch.md)

## Description

core: record in the sase-core journal whether a submit was attempted, and admit reservations that provably never reached one.

## Notes

[2026-12-22T05:39:31Z · dev-1l.1.1] Contract for the host and bridge phases:
- Binding: `approved_launch_mark_submitting(db_path, project, request_id, proc_id)` returns the reservation dict. It raises ValueError on every refusal, so submit nothing if it raises. While admission is paused it refuses even an exact replay.
- `reservations[].submit_phase` is `preparing`, `submitting`, or absent (row written before journal version 2). It stays on the row after `submitted`, `launched` or `released`, so check `state` first.
- A resumable grant gets verdict `admit` with reason_code `submit_resumable`. When the per-pass cap defers it, the verdict is `defer` with reason_code `tick_cap`, not `submit_resumable`.
- An expired `preparing` reservation meets the daily cap first, as before, so it can show `daily_cap` instead of `launch_unproven`.
- Replaying reserve never refreshes `reserved_at`, so the 900-second window (`RESUMABLE_SUBMIT_WINDOW_SECONDS`) runs from the first reservation.
- Rollout edge: a host that has this core but not the host phase never writes `submitting`. If it dies between submit and acknowledgement, its row still says `preparing`, and a host upgraded within 15 minutes could resume it unless launch proof or active-launch reuse catches it first. Shipping both phases in one `sase update` avoids this.

[2026-12-22T05:39:37Z · dev-1l.1.1] sase-core now records submit progress and admits resumable reservations: journal version 2 with an in-place v1 migration, `submit_phase`, `approved_launch_mark_submitting` and its binding, the stricter `mark_submitted`, and `submit_resumable` with a 900-second window. Verified on the final tree with every step of the sase-core gate at workspace scope: fmt-check, features, clippy -D warnings, all lib, bin, integration and doc tests (0 failures), and script-test. I ran those steps in parallel through check.sh and just, not as one `sase tool run check`, so no ToolRun record exists for the gate. New tests cover the populated v1 migration, concurrent openers, every phase transition and refusal, both age boundaries, proof over resume, a full daily cap, and each earlier predicate. The host finalizer commits the sase-core change when this turn ends.

## Dependencies

- **Blocks:** [dev-1l.1.2](dev-1l.1.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1l.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.1/README.md) | [dev-1l.1.1](dev-1l.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1l.1.1][1] | Confirm the close and notes were recorded | 2 |
| read-by | [agent:dev-1l.1.2][2] | Need what phase 1 landed | 1 |
| read-by | [agent:dev-1l.1.3][3] | What phase 1 landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.3/README.md

<!-- sase:referenced-by:end -->
