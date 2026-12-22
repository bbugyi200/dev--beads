# Bead: dev-1f.1 — Read-only \`sase artifact resolve\` batch command (sase)

[Bead Pages](../README.md) / [dev-1f](README.md) / dev-1f.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.dev-1c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.dev-1c.plan.md) · **Assignee:** `dev-1f.1` · **Size:** medium
**Created:** 2026-12-21 13:45:06 EST · **Closed:** 2026-12-21 14:58:13 EST
**Plan:** [202612/agent\_evidence\_links.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/agent_evidence_links.md)

## Description

resolve-cli: add `sase artifact resolve -p <project> -j -- <item>...`, which turns evidence strings into verified, commit-pinned GitHub URLs with a per-item status (linked, linked_other, unverified, missing, local_only, text), checking a fetched remote. It never creates clones and never reads artifact bodies.

## Notes

[2026-12-21T19:58:01Z · dev-1f.1] PROPOSED FOLLOW-UP: Track the existing dev-10 Symvision failure: `sase tool run check` run 487dd0122f53164bda206cc1468a8ae5 reports the same five unreferenced sase-bob URI pragmas in unchanged src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py; dev-10 already owns this clean-base CI failure.

[2026-12-21T19:58:13Z · dev-1f.1] Implemented the read-only artifact resolve CLI with project-aware document/commit lookup, pinned URLs, bounded fetches, and per-item JSON/text statuses. Focused resolver and parser tests passed (24). Full sase tool run check 487dd0122f53164bda206cc1468a8ae5 passed through mypy but stopped at the pre-existing dev-10 Symvision pragma failure in unchanged files; recorded that follow-up on this phase.

## Dependencies

- **Blocks:** [dev-1f.3](dev-1f.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-1f.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.1/README.md) | [dev-1f.1](dev-1f.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1f.1][1] | Need notes, remaining work, and design file path | 5 |
| read-by | [agent:dev-1f.4][2] | Check dependency phase statuses for relink | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.1/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-1f.4/README.md

<!-- sase:referenced-by:end -->
