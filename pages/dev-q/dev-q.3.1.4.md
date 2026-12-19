# Bead: dev-q.3.1.4 — Add TUI Scope toggle, capability badges, and conflict/retry UX

[Bead Pages](../README.md) / [dev-q.3.1](dev-q.3.1.md) / dev-q.3.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) · **Assignee:** `dev-q.3.1.4` · **Size:** medium
**Created:** 2026-12-18 11:39:41 EST · **Closed:** 2026-12-18 23:10:32 EST
**Plan:** [202612/sase\_cutover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_cutover.md)

## Description

sase-tui-ux: upgrade gt, gT, and gX modals with a focusable Scope toggle, smart Scope default preserving explicit overrides, plain-word capability badges, stale-digest conflict recovery retaining body/caret/scope with Reload and Review diff, targeted chezmoi apply partial-failure retry UX, preserved macro authoring in gX, updated help popups, and refreshed TUI PNG snapshots.

## Notes

[2026-12-19T03:42:05Z · dev-q.3.1.4] PROPOSED FOLLOW-UP: test_late_prefill_dropped_after_dismissal fails on clean HEAD 6e096579ad — `_pending_space_prefill` remains set after dismissal

[2026-12-19T03:42:09Z · dev-q.3.1.4] PROPOSED FOLLOW-UP: test_pending_placeholder_kill_intent_is_found_exactly_once fails on clean HEAD 6e096579ad — record stays KILL_PREPARING instead of KILL_PENDING

[2026-12-19T03:42:12Z · dev-q.3.1.4] PROPOSED FOLLOW-UP: test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads is flaky under scoped just check — passed isolated on dirty tree and clean HEAD 6e096579ad

[2026-12-19T04:10:32Z · dev-q.3.1.4] gt/gT/gX Scope toggle, badges, conflict/retry, and inspected goldens; just fix green; sase tool run check 2c2cf88bf781208acbb589f06eaba39c lint/mypy/symvision green; owned help-key failure fixed; remaining scoped failures reproduce on clean HEAD 6e096579ad and are recorded as PROPOSED FOLLOW-UP; no leftover --epic-symbol rows

## Dependencies

- **Depends on:** [dev-q.3.1.3](dev-q.3.1.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.3.1.5](dev-q.3.1.5.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.3.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.4/README.md) | [dev-q.3.1.4](dev-q.3.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.4][1] | Need notes, DECISIONS, and full remaining bead fields | 7 |
| read-by | [agent:dev-q.3.1.6.land--code][2] | Recheck the landed parent descendants, notes, resolutions, and post-child drift before completing dev-q.3.1 | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md

<!-- sase:referenced-by:end -->
