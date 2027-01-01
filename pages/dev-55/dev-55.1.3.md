# Bead: dev-55.1.3 — Offer auto from %o:a, %sa, and the MACHINE menu

[Bead Pages](../README.md) / [dev-55.1](dev-55.1.md) / dev-55.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.plan.md) · **Assignee:** `dev-55.1.3` · **Size:** medium
**Created:** 2026-12-31 17:09:04 EST · **Closed:** 2026-12-31 22:45:46 EST
**Plan:** [202612/capacity\_pacing.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md)

## Description

expand: add the optional fill edit to bob-cli's %o:a lead and %sa rewrite, list auto last in the MACHINE menu, and prove the typing lanes stay fast.

## Notes

[2027-01-01T03:45:35Z · dev-55.1.3] PROPOSED FOLLOW-UP: The turn-on live check can't run as written by an agent — Bryan's real config has an agent signature, so bob refuses a dry run of '%o:agent %sase:auto' (and even '%sase:auto' alone) with agent_request_refused. Use a throwaway vault and config, or ask Bryan to run that command.

[2027-01-01T03:45:40Z · dev-55.1.3] For the mac phase: auto_apply.lead.fill never has requires (the lead's own covers it). The capture-rewrite fill has requires on existing tasks, same-line notes included. insert_at always equals the caret after the earlier edit. The auto row has label 'Bob picks by free capacity' and no hue, accelerator or default. Its detail counts earlier agents in the draft, as the preview does.

[2027-01-01T03:45:46Z · dev-55.1.3] Added the optional fill edit for %o:a and %sa, the auto row (last in the MACHINE menu and shell completion) and 'not automatic' on excluded machines. With pacing off, replies match today's. Verified sase tool run check (f8361322de8cf1a777135a78fcbe5de6, passed; only docs pages changed after it), just docs-check (449 passed, 1 skipped font test), git diff --check, no epic symbols. Release A/B against 7211db531 and 3cf41341a: no lane's p50 rose over 4% or p95 over 11%, so the 20% gate passes. Tag-chain and the auto preview were timed in a throwaway vault, because bob refuses agent requests from agents under the real config. Numbers are in docs/develop/capture-performance.md. No Mac run.

## Dependencies

- **Depends on:** [dev-55.1.2](dev-55.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [dev-55.1.4](dev-55.1.4.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-55.1.3](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.3/README.md) | [dev-55.1.3](dev-55.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-55.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:dev-55.1.5][2] | Check earlier phase notes before turn-on | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.3/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md

<!-- sase:referenced-by:end -->
