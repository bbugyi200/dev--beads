# Bead: beads-2.8 — sase bob bind, refresh, and scan --dry-run (bob-sase)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.8` · **Size:** medium
**Created:** 2026-12-14 22:21:06 EST · **Closed:** 2026-12-15 03:15:49 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

bridge-commands: after-the-fact sase bob bind, manual refresh of stale agent notes, and a write-nothing scan that routes tagged tasks to SASE projects and classifies privacy and refusals.

## Notes

[2026-12-15T08:15:26Z · beads-2.8] PROPOSED FOLLOW-UP: bob agents bind/update cannot take real instants — an after-the-fact `sase bob bind` (and `refresh`) stamps launched_at, ended_at, and the Work Log "picked up" line at bind/refresh time, not when the agent really started/ended (the real end survives only in the timeline event text, e.g. "run ended 2026-12-15 02:55 EST · sase DONE · 7 commits"); add `bob agents bind --launched-at` and `bob agents update --ended-at` (bob-cli) and pass SASE started_at / done.json finished_at from bob-sase.

[2026-12-15T08:15:30Z · beads-2.8] PROPOSED FOLLOW-UP: `sase bob refresh` cannot see runs that aged out of `sase agent list -a` (50 most recent finished per project) — such a note bound on this host becomes `unknown` even when its run left a done.json; a SASE lookup by agent name + run key (or an artifacts-dir query) would let refresh record the real end instead.

[2026-12-15T08:15:33Z · beads-2.8] PROPOSED FOLLOW-UP: SASE repo metadata (`sase repo list --json`) carries no visibility for a project's bead store, so `sase bob scan` shells out to `gh repo view --json visibility` with a 1-day cache in $SASE_HOME/bob_sase/store_visibility.json (unknown = public); bob-sase already reads a `visibility`/`private` repo field if SASE ever adds one.

[2026-12-15T08:15:37Z · beads-2.8] PROPOSED FOLLOW-UP: bob-sase decision record for scan routing — per-note precedence (bob_sase.routes override > sase_project: > stem > project_name_aliases, first note up the parent chain wins, so a nearer note beats a farther override), an explicit override/sase_project: naming no enabled project refuses instead of falling through, and unknown bead-store visibility counts as public; not written here because phase workers may not edit sase/memory.

[2026-12-15T08:15:49Z · beads-2.8] Shipped sase bob bind / refresh / scan --dry-run in bobs-org/bob-sase (uncommitted at close; committed by this turn's finalizer). New: sase_client.py (SaseClient over sase agent list -j -a, project list --json, repo list --all --json), run_end.py (done.json harvest: step_output._raw or transcript ## Response only; failed outcomes -> failed; no done.json -> unknown; settles via the macro's bob-return mapping), bridge.py (bind_agent: newest run or --run, bob agents bind with run/model/project, immediate end update if finished; refresh: non-terminal notes only, match by name+run, live -> left alone, finished -> end facts, over w/o end or aged out on this host -> unknown + hint, other-host notes skipped), scan.py + visibility.py (per-note route precedence override > sase_project > stem > aliases walking parent_chain, explicit unknown routes refuse, no-route hint; store visibility from repo metadata > 1-day cache > gh repo view, unknown = public; refusals blocked/later_epic/gmail/recurring/prj_line/no route/public or unknown store not in public_ok; default size medium; --dry-run required), commands.py (text + schema_version 1 JSON, exit 0/1/2). Docs: docs/commands.md (new), README, bob-contracts.md, default_config.yml. Verified: sase tool run check green in bob-sase (ruff, ruff format --check, mypy --strict, 275 tests, 98% coverage) with tests for every refusal path, alias/sase_project/stem routing, override precedence, unknown visibility treated as public, gh cache, bind running/done/failed/stopped/replay/unknown-agent/closed-task, refresh every path. E2E smoke with real bob 0.9.1 (agents bind) on a throwaway fixture vault plus real sase and gh reads: scan routed 7 tasks (private sase-spotify launchable, public bob-cli refused, unroutable refused) and left the vault byte-identical; bind of finished beads-2.7 settled review_thin with end facts, replay byte-identical; bind of live beads-2.8 stayed running; refresh skipped terminal and left live alone. Follow-ups recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Blocks:** [beads-2.10](beads-2.10.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [beads-2.7](beads-2.7.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.8/README.md) | [beads-2.8](beads-2.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:beads-2.10][1] | Need sibling phase notes (repo state, follow-ups) to plan rollout | 2 |
| read-by | [agent:beads-2.7][2] | Need sibling phase notes for bob-sase context and coordination | 1 |
| read-by | [agent:beads-2.8][3] | Need the phase scope and design file | 1 |
| read-by | [agent:research.9e.cdx][4] | Check current bridge and rollout handoff evidence | 1 |
| read-by | [agent:research.9e.cld][5] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][6] | Audit phase 8 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][7] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.8/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cdx/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
