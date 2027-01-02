# Bead: dev-66.1.6 — Show and edit an agent's level

[Bead Pages](../README.md) / [dev-66.1](dev-66.1.md) / dev-66.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-66.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-66.plan.md) · **Assignee:** `dev-66.1.6` · **Size:** medium
**Created:** 2027-01-01 14:21:07 EST · **Closed:** 2027-01-02 08:44:44 EST
**Plan:** [202701/urgency\_profiles.md](https://github.com/bugyi-life/dev--plans/blob/main/202701/urgency_profiles.md)

## Description

rows: show the level on agent rows and in the Queue field, on other machines' rows too, and edit it in the wait editor.

## Notes

[2027-01-02T13:44:24Z · dev-66.1.6] PROPOSED FOLLOW-UP: test_the_why_line_belongs_to_the_bead_that_was_opened fails in deep checkout paths — tests/ace/tui/modals/test_bead_preview_modal.py passes in /tmp but fails on the clean base (e9c49d12ad) inside a dev_<N>/sase/repos/external/projects/sase checkout: the title line wraps, so "in progress" is not on lines[-2].

[2027-01-02T13:44:29Z · dev-66.1.6] PROPOSED FOLLOW-UP: another machine's running planner with a level that applies to everyone (U0) reads "worker turns: U0" — the fleet summary (sase-core fleet_contract/urgency.rs) decides later_turns from the role alone, because it has no urgency table. The level itself is right, and queued rows and local rows are not affected.

[2027-01-02T13:44:34Z · dev-66.1.6] PROPOSED FOLLOW-UP: sase checks need two paths set by hand when sase is opened as an external repo — lint (symvision) fails until sase-bob is opened and SYMVISION_EXTERNAL_REPO_PATHS points to it, and without SASE_CORE_DIR the recipes clone an unchanged sase-core instead of using the opened one.

[2027-01-02T13:44:44Z · dev-66.1.6] Rows show U2 in place of cN for queued agents and for any typed or picked level (U2 c10 when a typed limit wins); the Queue field says 'own limit 28 = U2 · Active' and a planner 'worker turns: U2'. Other machines send their level and limit in the fleet summary. The wait editor (w) lists the levels with today's limit and priority; picking one clears a typed limit and priority, is saved on the agent, never restarts it when only the level changes, and later turns follow it. Help, glyph and runner-slot docs updated. Verified: sase-core 'sase tool run check' passed. sase check on the code merged with phases jobs and travel: every lint and docs stage passed; full suite 40364 passed, 3 failed. One was mine (marker audit, two new writers not registered), fixed and retested alone, the whole suite was not rerun after that test-only fix. The other two, test_bead_preview_modal why-line and test_publication_without_target_warns, also fail on the clean base at this checkout path. 4 new PNG snapshots; the archive help one moved by the new help line; the other 367 agent-related snapshots that ran did not need an update.

## Dependencies

- **Depends on:** [dev-66.1.2](dev-66.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [dev-66.1.8](dev-66.1.8.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-66.1.6](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md) | [dev-66.1.6](dev-66.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-66.1.6][1] | Check for changes before finishing | 3 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-66.1.6/README.md

<!-- sase:referenced-by:end -->
