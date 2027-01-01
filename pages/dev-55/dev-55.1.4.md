# Bead: dev-55.1.4 — Bob Mac Capture applies auto and takes it back with Backspace

[Bead Pages](../README.md) / [dev-55.1](dev-55.1.md) / dev-55.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.plan.md) · **Assignee:** `dev-55.1.4` · **Size:** medium
**Created:** 2026-12-31 17:09:04 EST · **Closed:** 2027-01-01 00:59:32 EST
**Plan:** [202612/capacity\_pacing.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md)

## Description

mac: apply Bob's fill edit as its own undo step, make the first Backspace remove it and open the machine menu, and finish the preview line with Bob's words.

## Notes

[2027-01-01T05:59:32Z · dev-55.1.4--3] Landed in bob-mac-capture as af4d54a7 on origin/master. Verified: Scripts/macos-ci-check --landed passed for af4d54a7 by matching its tree (ffd4ba65) to green macOS CI run 53092650974; lint, build and all 4340 Linux tests passed; the sase-auto-menu and sase-auto-preview-line images were reviewed in light and dark. Not verified at close: master run 53097380170 for the commit itself was still in progress (scripts job green, macos job running); only it checks the landed bundle stamp. Behavior to know: %sa on an existing task keeps the last dry-run report through the keys % s a, because the %s dry run fails and clears the preview. Fixtures were recorded from bob 0.11.0+gbe56bf2. The commit also fixes TaskGotoPickerPresentationTests, which expected "Oct 3" without a year and failed once 2027 began.

## Dependencies

- **Depends on:** [dev-55.1.3](dev-55.1.3.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-55.1.5](dev-55.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-55.1.4](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.1.4.md) | [dev-55.1.4](dev-55.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-55.1.5][1] | Check earlier phase notes before turn-on | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md

<!-- sase:referenced-by:end -->
