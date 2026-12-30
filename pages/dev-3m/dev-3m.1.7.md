# Bead: dev-3m.1.7 — Let a running agent claim by bead ID or plan

[Bead Pages](../README.md) / [dev-3m.1](dev-3m.1.md) / dev-3m.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-3m.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-3m.plan.md) · **Assignee:** `dev-3m.1.7` · **Size:** medium
**Created:** 2026-12-29 10:25:32 EST · **Closed:** 2026-12-29 21:38:29 EST
**Plan:** [202612/bob\_failed\_run\_takeover.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_failed_run_takeover.md)

## Description

bob_claim: In sase-bob, let `sase bob claim` accept a Bob bead ID or a plan, apply the same takeover rule, and print the return instructions; update the `/bob_claim` skill to match. See "Phase bob_claim" in the epic plan.

## Notes

[2026-12-30T02:38:29Z · dev-3m.1.7] Completed phase bob_claim in sase-bob and swapped dev-3m.1.7 epic-symbol rows in sase for sase-bob URI pragmas.

sase-bob:
- Added src/bob_sase/claim_bead.py + SasePlanResolver / SaseRunningBeadClaimer in src/bob_sase/sase_api.py and wired sase bob claim (<target>) to accept Bob bead IDs and plans alongside task locators, keeping assign_in_progress_in_store strict for fresh drafts.
- Enforces SASE's takeover rule via claim_bead_for_running_agent (read-only refuse_held_bead on --dry-run), refuses non-Bob beads (not_a_bob_bead with what to do instead), wrong project (project_mismatch), already-bound agents (already_bound / worker_already_attached / turn_bead_conflict), declined runs (pointing to Request changes), and closed beads (bead_closed with sase bead open hint).
- Binds agent_meta.json['bead_id'], resumes Failed cards via bob agents update --resume (honoring old_bob = skip, stale_run, dropped/logged/replaced/foreign cards, and crash-interrupted running cards) + Ledger.take_over, prints takeover notice + fresh-claim delivery instructions (direct mode for approved plans, plan mode for solo takeover of planning swarms, solo research self-registration), and replays idempotently (already_attached) with zero mutations.
- Updated src/bob_sase/skills/bob_claim.md (not deployed to chezmoi), docs/commands.md, docs/dispatch.md, cli.py, and commands.py.

sase:
- Added '# symvision: https://github.com/bobs-org/sase-bob.git' pragmas to RunningBeadClaim and claim_bead_for_running_agent in src/sase/agent/running_bead_claim.py and removed the two dev-3m.1.7 --epic-symbol rows from Justfile.

Verified:
- sase-bob (paired with source sase + sase-core + source sase-research-artifacts per dev-15): ruff format --check (214 files), ruff check, mypy --strict (70 files), tests/test_claim_bead.py (75 passed, 98.72% branch coverage on claim_bead.py), tests/test_sase_api.py with GIT_EDITOR=true per dev-u (246 passed incl. 3 new real-SASE contract tests), full remaining suite with isolated HOME per dev-1n + GIT_EDITOR=true (4248 passed) + tests/test_tick_world.py under normal HOME (2 passed) — 4496/4496 passing.
- sase: tools/check_epic_symbol_freshness, symvision with SYMVISION_EXTERNAL_REPO_PATHS=<sase-bob>, fmt-py-check, fmt-md-check, fmt-docs-check, docs-gen-check, model-policy-check, lint-keep-sorted, _lint-ruff, _lint-mypy (7419 source + 120 tools), _lint-flags, _lint-pyscripts, _lint-test-waits, _lint-shared-utilities, _lint-eager-annotations, _lint-changelog, _lint-patch-stitch-terminology, docs-lint, validate, validate-committed-plans, tests/test_bead_takeover_claim.py (15 passed), tests/test_bead_takeover_launch.py (19 passed), tests/test_plan_coder_bind.py (40 passed), epic-symbol test files (34 passed).
- sase bead epic-symbols dev-3m.1.7 reported zero leftovers in dev, sase, and sase-bob.

Handoff for dev-3m.1.8 (proof): sase bob claim <bead-id> and sase bob claim <plan> emit JSON fields status, reason, bead_id, request_id, mode, project, note_stem, worker_agent, notice, delivery_instructions. Watch out for dev-15 (install source sase-research-artifacts), dev-1n (isolated HOME for test_macro_workflow.py), and dev-u (GIT_EDITOR=true in agent shells).

## Dependencies

- **Depends on:** [dev-3m.1.6](dev-3m.1.6.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [dev-3m.1.8](dev-3m.1.8.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-3m.1.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.7/README.md) | [dev-3m.1.7](dev-3m.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-3m.1.7][1] | Need the phase scope and design file | 3 |
| read-by | [agent:dev-3m.1.8][2] | Need earlier phase notes for proof phase | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.1.8/README.md

<!-- sase:referenced-by:end -->
