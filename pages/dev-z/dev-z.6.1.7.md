# Bead: dev-z.6.1.7 — Remove the obsolete entries from the managed Bob configuration

[Bead Pages](../README.md) / [dev-z.6.1](dev-z.6.1.md) / dev-z.6.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.7` · **Size:** small
**Created:** 2026-12-21 07:31:52 EST · **Closed:** 2026-12-21 13:17:39 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

## Description

tag-config: Update chezmoi's capture.tags and comments, check the resulting catalog, and arrange the required post-commit apply before plugin deployment.

## Notes

[2026-12-21T18:17:39Z · dev-z.6.1.7] Removed agent_plan and agent_research from chezmoi capture.tags and fixed the built-ins comment. New Bob binary with BOB_CONFIG_FILE on the staged config listed agent (accelerator a), off, on, hide with zero warnings and no retired names. Stale HEAD config warned and skipped both retired entries. Plugin allowlist, snippets, other tag order, and accelerators unchanged. Post-commit chezmoi update -a --force is the first dependent deployment step of dev-z.6.1.8 before plugin sync.

## Dependencies

- **Depends on:** [dev-z.6.1.5](dev-z.6.1.5.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [dev-z.6.1.8](dev-z.6.1.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.7/README.md) | [dev-z.6.1.7](dev-z.6.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0c9bd31`](https://github.com/bbugyi200/dotfiles/commit/0c9bd315d71cb8635cdc067dd55aa178466a5e86) | feat(bob): drop retired agent\_plan and agent\_research capture tags | [dev-z.6.1.7](dev-z.6.1.7.md) | 2026-12-21 13:19:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-z.6.1.10][1] | Need landed evidence and notes for the round-trip matrix | 1 |
| read-by | [agent:dev-z.6.1.7][2] | Need the phase scope and design file | 5 |
| read-by | [agent:dev-z.6.1.8][3] | Need tag-config results and post-commit apply status | 1 |
| read-by | [agent:dev-z.6.1.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:dev-z.land][5] | Legend landing: audit grandchild notes for follow-ups and NO COMMIT entries | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.7/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md

<!-- sase:referenced-by:end -->
