# Bead: dev-4s.1.6 — Teach every reader about contributions (sase-core, sase)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.6` · **Size:** medium
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 07:58:09 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

event: add the contribution event and read it everywhere, without writing any yet.

## Notes

[2026-12-31T12:57:43Z · dev-4s.1.6] For dev-4s.1.7 (contribute) and dev-4s.1.4/show: the core write is ready but has no caller. Binding bead_record_contribution(beads_dir, issue_id, request, origin=...) takes agent, outcome (done|failed|stopped), summary (one line, 160 chars max), model, started_at, finished_at, tries, refs, more_refs, unread, recorded_by, now. Core keeps one row per agent, replaces it in place, writes no event for an identical save, dedupes refs, and moves refs past 12 into more_refs. Run just ratchet-core-revision in sase before calling it. sase show/search JSON (issue_to_wire_dict) leaves contributions out on purpose, pinned by a test, so a follower still working cannot read other followers results there; expose them through followers[] with results_hidden.

[2026-12-31T12:57:47Z · dev-4s.1.6] PROPOSED FOLLOW-UP: sase touch glyphs do not know the verb "returned" — src/sase/bead/touch_glyphs.py lists it in neither EDITED_VERBS nor TOUCH_VERB_ORDER, though the core touch index emits it, so a touch row for a recorded return falls back to the plain glyph. Present before this phase.

[2026-12-31T12:57:53Z · dev-4s.1.6] PROPOSED FOLLOW-UP: corroborate dev-t — test_publication_without_target_warns_but_keeps_primary_successful fails in an agent-opened sase checkout. Reproduced on clean sase 4ccfd8195f at a 96-character path; passes there at a short path.

[2026-12-31T12:57:58Z · dev-4s.1.6] PROPOSED FOLLOW-UP: corroborate dev-10 — with sase/repos/linked/sase-bob absent, symvision used a stale cached sase-bob clone and reported eight pragma errors; pointing SYMVISION_EXTERNAL_REPO_PATHS at a current checkout clears them.

[2026-12-31T12:58:02Z · dev-4s.1.6] PROPOSED FOLLOW-UP: corroborate dev-11 — query_cache identical_revalidate_is_cheaper_than_cold_decode failed once in a loaded sase-core gate (469 ms vs 434 ms), then passed alone and in the next full gate.

[2026-12-31T12:58:09Z · dev-4s.1.6] Added contribution_recorded and the contributions list in sase-core, read by the projection, read model (reducer 6), history, search, touch index (schema 5), bead pages and the sase model; nothing writes one yet. Tests cover replacement, two machines adding different agents, a closed bead, an upgraded read model, and that status, return, resolution and updated_at stay put. sase-core gate passed on db0d2c65 (run 58da2c887d468d331b61952b63bae215). sase gate on 4ccfd8195f (run d50322c8d9fe19104b583e2f4a0394b3): every stage passed except scoped tests, 31844 passed and 1 failed; that failure is dev-t and reproduces on the clean base at the same path length. symvision was run against a current sase-bob checkout because of dev-10. A script on a core built before the last upstream merge showed sase reading contributions end to end.

## Dependencies

- **Blocks:** [dev-4s.1.7](dev-4s.1.7.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.6](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.6/README.md) | [dev-4s.1.6](dev-4s.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4s.1.6][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-4s.1.7][2] | Sibling state and notes for the contribute phase | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.6/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md

<!-- sase:referenced-by:end -->
