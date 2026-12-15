# Bead: beads-2.10 — Install, document, and smoke-test the loop (chezmoi + dev)

[Bead Pages](../README.md) / [beads-2](README.md) / beads-2.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.10` · **Size:** small
**Created:** 2026-12-14 22:21:06 EST · **Closed:** 2026-12-15 03:39:25 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

## Description

rollout: install bob-sase on every host through chezmoi, seed personal config, update the dev README loop text, smoke-test end to end on a fixture vault, and leave Bryan a live-pilot checklist.

## Notes

[2026-12-15T08:37:37Z · beads-2.10] PROPOSED FOLLOW-UP: sase install-dev drops non-PyPI plugin sources in dev mode — tools/_sase_install_plan.py _resolve_dev_plugin rewrites a git/url/path plugin (receipt entry or --with "bob-sase @ git+…") to a bare PyPI requirement whenever no durable sibling <sase>/../<name> exists, so a plugin that is not on PyPI (bob-sase is "Private :: Do Not Upload") installed via `sase plugin install <git-url>` or bob-sase README's `uv tool install sase --with "bob-sase @ git+…"` makes the next `acei`/install-dev fail to resolve. Verified by calling _resolve_dev_plugin directly (git receipt -> desired bare `bob-sase`). Fix in sase: keep git/url/path sources for unpublished plugins (as PyPI mode already does for editable ones: "stays editable · not on PyPI") and let --with take an editable path. Rollout workaround: chezmoi links ~/projects/github/sase-org/bob-sase -> ../bobs-org/bob-sase so the sibling rule finds the bobs-org checkout.

[2026-12-15T08:37:41Z · beads-2.10] PROPOSED FOLLOW-UP: bob-sase README "Install" section recommends `uv tool install sase --with "bob-sase @ git+https://github.com/bobs-org/bob-sase"`, which replaces Bryan's editable dev install and is later dropped by install-dev (see the sase install-dev follow-up). Document the path the hosts actually use: clone to ~/projects/github/bobs-org/bob-sase (or `sase project add gh:bobs-org/bob-sase`), rely on the chezmoi sibling link ~/projects/github/sase-org/bob-sase, then `acei --with bob-sase` once; later `acei --sync` keeps and pulls it.

[2026-12-15T08:37:53Z · beads-2.10] Rollout smoke test (fixture vault only): harness + its passing log. Rerun: rm -rf RUN && mkdir RUN && <bob-sase>/.venv/bin/python -I smoke.py <bob-sase checkout> <bob built from bob-cli b779151f> <chezmoi home/dot_config/sase/sase.yml> RUN

🔒 smoke.py
🔒 smoke.log

[2026-12-15T08:39:25Z · beads-2.10] Rollout landed in chezmoi + dev.
CHEZMOI: home/dot_config/sase/sase.yml adds bob_sase: public_ok seed [bob-cli, bob-plugins, sase, sase-spotify, tailnet] (plan Q7) and routes {sase_actstat: actstat} (that live note's parent [[sase]] would otherwise route actstat tasks to sase). home/projects/github/sase-org/symlink_bob-sase -> ../bobs-org/bob-sase (scoped to athena/apollo/mac in .chezmoiignore) lets sase's own install-dev sibling rule install bob-sase as an editable durable checkout, the same shape sase-research-artifacts has on all three hosts (checked each receipt). Verified via _resolve_dev_plugin: first run "durable sibling checkout" add, later acei keep. A git or PyPI install would be dropped by install-dev (PROPOSED FOLLOW-UP). chezmoi just check green (755 bashunit, 26 pytest). chezmoi --source renders the link and the config.
INSTALL: install-dev refuses to run inside an agent, so I staged gate custom-66d23a22-16e9-4aa8-9443-de61c942c6c6. On each selected host it runs chezmoi update -a --force, clones bobs-org/bob-sase if missing, runs install-dev -y --with bob-sase, then sase bob status. Option "register" runs `sase project add gh:bobs-org/bob-sase --yes` on athena; projects register through the CLI, not config. The gate's follow-up agent notes per-host results on this bead.
DEV: the README loop text now binds with #bob(dev:<block-id>), binds forgotten launches with sase bob bind, and renders the outcome through the bob-return block and agent-link chip. The rest of the page is unchanged.
SMOKE (fixture vault via BOB_DIR; bob built from bob-cli b779151f; bob-sase 97180b4 run through sase 0.18.1's real WorkflowExecutor; seeded config from the chezmoi sase.yml): scan --dry-run classified 5 tagged tasks. gkeep-images routed to bob-cli via alias and would launch (public store allowed by the public_ok seed). beds: no_route. lease: gmail. bridge: blocked (dep). dispatch: later_epic. Run A (stub SASE_AGENT_NAME bob-cli-k3, valid bob-return): bound, the prompt quoted the snapshot, the note went running -> review with evidence 2, and the task line plus Work Log byte-match the plan's plugins-off Markdown. Run B (no return block): running -> review_thin with a "no return block" event. Run C (failed run): the finally step set failed. Replaying A and B left the vault byte-identical. Post-bind scan: #agent was consumed and 4 tasks remain. Harness and log are attached. Reconfirmed beads-2.7 follow-up #3 (Work Log tab indent on childless tasks) at b779151f.
PILOT CHECKLIST (Bryan; these steps write the live vault): 1) Approve the install gate (deselect the Mac if it is asleep) and read its result note. 2) After the bob-cli train ships bob 0.10.0 (bob agents), update bob on each host, then run `bob plugins sync` for the agent chip. 3) Confirm `sase bob doctor` reports no errors. 4) Bind one TUI work launch with #bob(<note>:<block-id>). 5) Bind one research swarm (only research.<id>.final binds). 6) After one vault sync, confirm each task shows exactly one named chip (● running, then ✓ review · n), and that plugins-off Markdown (GitHub, nvim) reads as the plain [[agents/…|🤖 name]] link plus one Work Log line.

## Attachments

- 🔒 smoke.log · text/plain · 7.17383 KiB (private attachment)
- 🔒 smoke.py · text/x-python · 13.4795 KiB (private attachment)

## Dependencies

- **Depends on:** [beads-2.1](beads-2.1.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [beads-2.8](beads-2.8.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [beads-2.9](beads-2.9.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.10/README.md) | [beads-2.10](beads-2.10.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`6e70640`](https://github.com/bbugyi200/dev/commit/6e706407f86704a595969cc6e2b468c9d0a20287) | docs(readme): bind dev.md tasks to agents with the #bob macro | [beads-2.10](beads-2.10.md) | 2026-12-15 03:40:31 EST |
| chezmoi | [`chezmoi@28fb931`](https://github.com/bbugyi200/dotfiles/commit/28fb931d8c7a2fff51d97f039e7b66ba40c6247c) | feat(sase): seed bob\_sase config and link bob-sase as a plugin sibling | [beads-2.10](beads-2.10.md) | 2026-12-15 03:40:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9e.cdx][1] | Check current bridge and rollout handoff evidence | 1 |
| read-by | [agent:research.9e.cld][2] | Check phase progress and PROPOSED FOLLOW-UP notes to audit readiness for epic 2 | 1 |
| read-by | [agent:research.9e.gem][3] | Audit phase 10 of beads-2 for handoff readiness to Epic 2 | 1 |
| read-by | [agent:research.9e.mus][4] | Research post-beads-2 epics: need phase scope to find gaps | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cdx/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
