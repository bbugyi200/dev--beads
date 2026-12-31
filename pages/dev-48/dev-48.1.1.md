# Bead: dev-48.1.1 — Let a Bob redo ignore research links (sase-bob)

[Bead Pages](../README.md) / [dev-48.1](dev-48.1.md) / dev-48.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-48.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-48.plan.md) · **Assignee:** `dev-48.1.1` · **Size:** small
**Created:** 2026-12-30 09:00:00 EST · **Closed:** 2026-12-30 09:28:40 EST
**Plan:** [202612/research\_reasons.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/research_reasons.md)

## Description

lineage: make both redo checks in sase-bob look only at links to other beads.

## Notes

[2026-12-30T14:28:35Z · dev-48.1.1] PROPOSED FOLLOW-UP: sase-bob rebase-conflict contract tests fail under ambient GIT_EDITOR=false (already tracked by dev-u) — in ToolRun 232a2eae938e8b8b7e9b271a2ab7f59a (sase tool run check), all 14 failures in tests/test_sase_api.py aborted with "git rebase --continue failed: error: there was a problem with the editor 'false'" and all 14/14 passed when re-run with GIT_EDITOR=true.

[2026-12-30T14:28:40Z · dev-48.1.1] Restricted _ensure_derives_from_link and _link_previous_run in sase-bob src/bob_sase/sase_api.py to outgoing derives-from links targeting bead: via shared _outgoing_bead_derives_from helper, and added unit tests in tests/test_sase_api.py covering research-link-alone, research-beside-right-bead, and wrong-bead refusal for both helpers. Verified with sase tool run check (ToolRun 232a2eae938e8b8b7e9b271a2ab7f59a): ruff check, ruff format --check, mypy --strict (72 files), 92.57% branch coverage, 4691/4705 passed; all 14 failures were pre-existing GIT_EDITOR=false rebase-continue failures tracked by dev-u and passed 14/14 when re-run under GIT_EDITOR=true.

## Dependencies

- **Blocks:** [dev-48.1.6](dev-48.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-48.1.1](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.1/README.md) | [dev-48.1.1](dev-48.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-48.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:dev-48.1.7][2] | Check phase notes and outcomes before writing e2e proof tests | 1 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.1/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-48.1.7/README.md

<!-- sase:referenced-by:end -->
