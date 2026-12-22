# Bead: dev-1f.2 — Renderer-owned evidence links in agent notes (bob-cli)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.2` · **Size:** medium
**Created:** 2026-12-21 13:45:06 EST · **Closed:** 2026-12-21 15:28:39 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

note-links: `--evidence-json` items may be {text, link} objects. bob checks the URL against a policy and appends one renderer-owned suffix after the inert text. The parser strips the suffix, `show -f json` adds evidence_links[], every writer keeps the links, and a new links-only `bob agents relink` verb rewrites them.

## Notes

[2026-12-21T20:27:31Z · dev-1f.2] PROPOSED FOLLOW-UP: decisions:evidence-links-are-host-resolved — add a Bob CLI architecture decision record when the rollout phase updates public research links.

[2026-12-21T20:27:38Z · dev-1f.2] PROPOSED FOLLOW-UP: docs-check word budgets — trim docs/develop/plugins/plugin-apis.md (10737/8000) and docs/reference/plugins/bob-navigation-hotkeys.md (6026/6000); just docs-check reproduces only these failures on this phase, and dev-z.6.1.9 already tracks the same baseline issue.

[2026-12-21T20:28:39Z · dev-1f.2] Implemented structured, policy-validated renderer-owned evidence links and guarded relink; cargo tests and just check passed, docs-gen passed, and epic-symbols is clear. just docs-check leaves only the two pre-existing word-budget overages tracked by dev-z.6.1.9.

## Dependencies

- **Blocks:** [dev-1f.3](dev-1f.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.2/README.md) | [dev-1f.2](dev-1f.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.2][1] | Need phase notes check after implementation progress | 3 |
| read-by | [agent:dev-1f.4][2] | Check dependency phase statuses for relink | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.2/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md

<!-- sase:referenced-by:end -->
