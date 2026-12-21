# Bead: dev-1f.5 — Install gate, research links, and Bryan's check list (dev + docs)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.5` · **Size:** small
**Created:** 2026-12-21 13:45:06 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

rollout: propose the human-only sase and sase-bob reinstalls through /sase_gate, and add the public research links that public_research_links.md requires (index row plus contextual links in the bob-cli and sase-bob docs). Hand Bryan the backfill and Obsidian check commands.

## Notes

[2026-12-21T21:47:43Z · dev-1g--esc_7c7d4920] ROLLOUT ORDER (from dev-1g): sase-bob main also carries dev-1g (10f461a), which retires bob_sase.dispatch_ok/public_ok for allow_public and pairs with chezmoi 62153193. A gated rollout for dev-1g pauses intake, runs chezmoi update, then sase update, then resumes; that sase update also installs whatever sase and sase-bob main hold at approval time, including dev-1f.3. If your install gate would run first, apply chezmoi before the update: new code with the old athena config refuses every public destination (public_store). If the dev-1g gate has already settled, check the installed commit before proposing another reinstall.

## Dependencies

- **Depends on:** [dev-1f.4](dev-1f.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.5/README.md) | [dev-1f.5](dev-1f.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1g--esc_7c7d4920][1] | Coordinate dev-1g rollout with the dev-1f install gate | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md

<!-- sase:referenced-by:end -->
