# Bead: dev-z.6.1 — Migrate open Bob delegations and retire the two legacy agent tags

[Bead Pages](../README.md) / [dev-z.6](dev-z.6.md) / dev-z.6.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) · **Assignee:** `dev-z.6.1.land`
**Created:** 2026-12-21 07:31:51 EST
**Plan:** [202612/retire\_bob\_agent\_tags.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/retire_bob_agent_tags.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/retire_bob_agent_tags.md

<!-- sase:links:end -->

## Description

Review and apply the exact vault conversion without relaunching history. Accept only #agent for new requests, teach the recipe replacements for #agent_plan and #agent_research, and verify declarative dispatch end to end.

## Notes

[2026-12-21T21:38:14Z · dev-1g--esc_7c7d4920] DISCOVERED ISSUE: 13 sase-bob real-binary e2e cases fail on current sase master (b1f2fd86fd) because dev-z.6.1.6 (sase c36f70375d) deleted src/sase/bead/work_research.py while sase-bob tests/e2e/real_sase_research.py:838 still imports _research_clan_slug from it: "ModuleNotFoundError: No module named 'sase.bead.work_research'". Affected: every test_real_sase_research.py case (10) and every test_real_sase_capture.py case (3). Repro in sase-bob with source SASE + sase-core: BOB_E2E_BIN=<debug bob> SASE_PYTHON_PATH=<sase> SASE_RUST_CORE_PATH=<sase-core> just e2e tests/e2e/test_real_sase_research.py. Impact: the research delivery, refusal, and capture proofs that dev-z.6.1.10's synthetic dispatch matrix relies on cannot run, although shipped sase-bob src/ does not import the module. _exercise_work_research needs porting to the declared swarm dispatch. Found while verifying dev-1g; not caused by it (the other 72 e2e cases pass).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.6.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md) | [dev-z.6.1](dev-z.6.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-1g--esc_7c7d4920][1] | Check whether this epic owns the work_research e2e breakage | 1 |
| read-by | [agent:dev-z.6.1.2][2] | Need epic DECISIONS and whether they authorize memory edits | 2 |
| read-by | [agent:dev-z.6.1.3][3] | Need parent epic scope and final decisions for the intake phase | 1 |
| read-by | [agent:dev-z.6.1.4][4] | Need DECISIONS field and notes from parent epic | 3 |
| read-by | [agent:dev-z.6.1.5][5] | Need the parent epic's final decisions before implementing this phase | 1 |
| read-by | [agent:dev-z.6.1.6][6] | need epic decisions and scope | 1 |
| read-by | [agent:dev-z.6.1.7][7] | Need parent epic DECISIONS and phase design | 2 |
| read-by | [agent:dev-z.6.1.8][8] | Need epic decisions and scope | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1g.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.2/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.5/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.6/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.7/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md

<!-- sase:referenced-by:end -->
