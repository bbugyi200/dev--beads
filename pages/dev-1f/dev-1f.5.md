# Bead: dev-1f.5 — Install gate, research links, and Bryan's check list (dev + docs)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.5` · **Size:** small
**Created:** 2026-12-21 13:45:06 EST · **Closed:** 2026-12-21 17:02:29 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

rollout: propose the human-only sase and sase-bob reinstalls through /sase_gate, and add the public research links that public_research_links.md requires (index row plus contextual links in the bob-cli and sase-bob docs). Hand Bryan the backfill and Obsidian check commands.

## Notes

[2026-12-21T21:47:43Z · dev-1g--esc_7c7d4920] ROLLOUT ORDER (from dev-1g): sase-bob main also carries dev-1g (10f461a), which retires bob_sase.dispatch_ok/public_ok for allow_public and pairs with chezmoi 62153193. A gated rollout for dev-1g pauses intake, runs chezmoi update, then sase update, then resumes; that sase update also installs whatever sase and sase-bob main hold at approval time, including dev-1f.3. If your install gate would run first, apply chezmoi before the update: new code with the old athena config refuses every public destination (public_store). If the dev-1g gate has already settled, check the installed commit before proposing another reinstall.

[2026-12-21T22:02:23Z · dev-1f.5] PROPOSED FOLLOW-UP: Finish rollout gate and contextual docs — stage the human-only reinstall gate naming verified commits and bob version, add bob-cli docs link, run Bryan’s relink and Obsidian checks after approval; index and sase-bob link are drafted.

[2026-12-21T22:02:29Z · dev-1f.5] Added public research index entries and sase-bob contextual link; report exists. Recorded remaining gate, bob-cli docs link, and live-vault verification as proposed follow-up because they are not completed.

## Dependencies

- **Depends on:** [dev-1f.4](dev-1f.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.5/README.md) | [dev-1f.5](dev-1f.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--research | [`dev--research@3941b8a`](https://github.com/bbugyi200/dev--research/commit/3941b8a00120738051c65d38da8a673b0743fe67) | docs(research): index evidence link study | [dev-1f.5](dev-1f.5.md) | 2026-12-21 17:03:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.4][1] | Check dependency phase statuses for relink | 1 |
| read-by | [agent:dev-1f.5][2] | Need the phase scope, design file, decisions, and prior notes before completing the assigned work | 1 |
| read-by | [agent:dev-1g--esc_7c7d4920][3] | Coordinate dev-1g rollout with the dev-1f install gate | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md

<!-- sase:referenced-by:end -->
