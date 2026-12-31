# Bead: dev-48.1 — Show the research behind a plan or bead, and why it matters

[Bead Pages](../README.md) / [dev-48](README.md) / dev-48.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.plan.md) · **Assignee:** `dev-48.1.land`
**Created:** 2026-12-30 09:00:00 EST · **Closed:** 2026-12-30 19:19:38 EST
**Plan:** [202612/research\_reasons.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/research_reasons.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md

<!-- sase:links:end -->

## Description

A plan names the reports that shaped it and what it took from each, and anyone who opens the bead or the approval screen sees those reasons without hunting for them.

## Notes

[2026-12-31T00:19:38Z · dev-48.1.land] Checked: all 7 phases are closed as done, and none has a NO COMMIT note. I read every phase note and every epic commit in sase-core, sase, sase-bob and sase-research-artifacts. They match the plan and its five final decisions. sase's core pin includes the `field` commit. The six proof groups from phase 7 passed again in separate runs on clean heads. sase CI passed on 0cc7dff82d, which contains the whole epic.

Integrated: I reviewed the sase and sase-core commits made since the epic began. One change was needed. On the approval screen, `R` could not open a report that existed only in the hidden research clone, or any report when the TUI ran outside the plan's project. It now finds reports the way `sase artifact read` does, in the plan's own project. It has three new tests and a docs line, and it commits with this turn.

Gate: `sase tool run check` on 91851c0a76 with that change passed every stage except scoped tests: 4604 passed and 3 failed. The 3 failures come from a test fake that leaks between tests. They also fail on the commit before the epic, and pass when run alone. Filed as dev-4k.

Skills: deployed `/sase_plan` and `/sase_new_task` to all 7 providers (chezmoi cb3218af).

Follow-ups:
- GIT_EDITOR=false failures (48.1.1 #1, 48.1.7 #1): already dev-u, evidence added.
- Symvision needs a sase-bob checkout (48.1.3 #3): already dev-10, evidence added.
- A legend can cite same-turn research in a new directory (48.1.3 #2): filed dev-4m.
- Skill formatting test fails (48.1.5 #1): filed dev-4l with the cause, which is that prettier obeys .gitignore for temporary files.
- Swarm reports no longer link to their drafts (plan): already dev-49.
- Count again how many plans name their report (plan): filed dev-4o, snoozed until 2027-01-13.
- Found while landing: flaky copy shelf test, filed dev-4n. More evidence added to dev-w and dev-2l.
- Adding reasons to older plans: not filed, because the backfill decision is no.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-48.1.land](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.land/README.md) | [dev-48.1](dev-48.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@16ea510`](https://github.com/bugyi-life/dev--plans/commit/16ea510727ed792cbc5b7b7314c2d15184c11656) | chore(plans): mark research\_reasons done | [dev-48.1](dev-48.1.md) | 2026-12-30 19:38:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-48.1.4][1] | Need epic context and notes | 2 |
| read-by | [agent:dev-48.1.5][2] | Check the new RESEARCH section on an epic | 1 |
| read-by | [agent:dev-48.1.7][3] | Need epic context and sibling phase status for dev-48.1.7 | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.4/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.5/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.7/README.md

<!-- sase:referenced-by:end -->
