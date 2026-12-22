# Bead: dev-1l.1.2 — Mark the submit attempt and resume interrupted launches

[Bead Pages](../README.md) / [dev-1l.1](dev-1l.1.md) / dev-1l.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1l](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1l.md) · **Assignee:** `dev-1l.1.2` · **Size:** medium
**Created:** 2026-12-22 00:04:22 EST · **Closed:** 2026-12-22 01:31:36 EST
**Plan:** [202612/resume\_interrupted\_launch.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/resume_interrupted_launch.md)

## Description

host: pin the core change, write the marker just before the proc submit, and let the triage pass finish an interrupted launch once.

## Notes

[2026-12-22T06:31:31Z · dev-1l.1.2] Contract for the bridge phase (dev-1l.1.3):
- `submit_task_launch_for_project` and `submit_task_launch_task` take an optional keyword `before_submit: Callable[[str], None]`. The admission pass always passes it.
- Must change in sase-bob: `_record_submit` in `tests/e2e/real_sase_harness.py` has a fixed signature. It must accept `before_submit` and call it with the proc ID it returns, before it records the submit. Without the parameter every admission stops with a TypeError before submitting. If it accepts the callback but never calls it, a lost acknowledgement leaves the row `preparing`, so the next pass resumes it and submits twice.
- `exercise_launch_boundary` and the `refuse`/`fake` doubles still fit: they omit the callback or take **kwargs.
- `admission._submit_task_launch(project, bead_id, before_submit)` now has three parameters. `_mark_submitted` is unchanged, so `lost_ack_admission` still works once the harness is fixed.
- Any submit failure still ends the pass. When it fails before the marker, the row stays `preparing` and each later pass retries it, so a lease that keeps failing can delay younger grants for up to 15 minutes. This keeps a broken host from reserving, and spending daily slots on, every waiting grant.
- A symvision run in a sase checkout without a linked sase-bob reads a stale cached clone and reports five missing references. Set `SYMVISION_EXTERNAL_REPO_PATHS` to the opened sase-bob checkout.

[2026-12-22T06:31:36Z · dev-1l.1.2] The triage pass now records the planned proc ID just before the submit and finishes a launch that was interrupted earlier, exactly once. The sase-core pin moved to 60b9df0f and the local binding was rebuilt from it. Verified in sase with `sase tool run check` (ToolRun 5b54baf59182c4bceec3b3fe43a37c86, exit 0, scoped tests included) plus both toobig gates. New tests SIGKILL a real child process: a kill during lease preparation ends with one proc row, one daily debit and a matching proc ID, and a kill just after the marker never submits again. They use real lease claims, proc rows and journal bindings, with the checkout preparation and proc supervisor stubbed. They also passed in six parallel runs. Other tests cover an expired window, a null phase, a pause before and during preparation, a human resolve both ways, and a repeating lease error. An earlier check run (208598e6) failed only in symvision because it read a stale sase-bob clone; the current sase-bob references all five symbols. sase-bob's own suite was not run: its e2e harness needs the change described in the previous note. The host finalizer commits the sase change when this turn ends.

## Dependencies

- **Depends on:** [dev-1l.1.1](dev-1l.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [dev-1l.1.3](dev-1l.1.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1l.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.2/README.md) | [dev-1l.1.2](dev-1l.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1l.1.2][1] | Confirm the close and notes were recorded | 2 |
| read-by | [agent:dev-1l.1.3][2] | What the prior phase landed | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1l.1.3/README.md

<!-- sase:referenced-by:end -->
