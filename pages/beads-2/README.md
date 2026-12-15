# Bead: beads-2 — Bob → SASE agent loop, epic 1: named agents on Bob tasks

[Bead Pages](../README.md) / beads-2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Created by:** [bbugyi200.athena.research.6t.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.6t.plan.md) · **Assignee:** `beads-2.land`
**Created:** 2026-12-14 22:21:04 EST · **Closed:** 2026-12-15 10:33:45 EST
**Plan:** [202612/bob\_sase\_agent\_identity.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_sase_agent_identity.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:beads-3][2] | beads-2's in-flight bob-cli phases (2.3, 2.5) run just docs-check and will hit this pre-existing glossary drift until it is fixed |
| related | [bead:beads-6][3] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-7][4] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-8][5] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-9][6] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-a][7] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-b][8] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-c][9] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-d][10] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-e][11] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-f][12] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-g][13] | Epic whose agent-link contract these leaks violate; its landing fixes (A2/B) covered the other title and copy surfaces |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-3/README.md
[3]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-6/README.md
[4]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-7/README.md
[5]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-8/README.md
[6]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-9/README.md
[7]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-a/README.md
[8]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-b/README.md
[9]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-c/README.md
[10]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-d/README.md
[11]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-e/README.md
[12]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-f/README.md
[13]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-g/README.md

<!-- sase:links:end -->

## Description

Every agent Bryan delegates a Bob task to (a TUI launch, a `sase run`, or a research swarm) is named on that task's own line by a link to a Bob-owned agent note. A chip shows the agent's live state and its return, and the `#agent` request family is reserved and classified by a dry run, ready for the dispatch epic.

## Notes

[2026-12-15T14:19:57Z · beads-2.land] LAND TRIAGE of every PROPOSED FOLLOW-UP (beads-2 land agent):
- 2.1#1 (stale sase_core_rs): new task beads-6.
- 2.1#2 (sase validate fails on the dev attachments sidecar): DISCOVERED ISSUE note on beads-1. Causal link: beads-1.3 sets the dev sidecar layout.
- 2.2#1, 2.4#1, 2.5#5 (bob-cli decision records): one memory task, beads-7.
- 2.2#2, 2.4#2 (Mac Capture agent_request tint, agent Go To Notes kind): beads-9.
- 2.2#3 (refusal for vault_rewrite and other direct writers): beads-a.
- 2.2#4 (highlights_ref swap flake): +1 on beads-4, same diagram-swap flake under parallel load.
- 2.4#3 (6000-word reference pages): beads-b.
- 2.5#1, 2.6#1 (bob-sase models/fixtures vs real bob JSON): DECLINED. Already fixed in bob-sase 848b27e: models read agent_note/request/warnings, and fixtures were re-recorded from real bob f79b2674. The land audit re-recorded them byte-identically.
- 2.5#2 (merge copies agent links), 2.5#3 (archive leaves agent notes stale), 2.5#4 (plugin titles show the 🤖 alias), 2.7#3 (Work Log tab indent), 2.9#2 (no agent-chip contract in bob-cli docs), 2.10#2 (bob-sase README Install), 2.10#11 (sase bob status calls warnings problems): EPIC WORK. Caused by this epic; planned in the landing tale.
- 2.7#1, 2.8#1, 2.8#2 (host artifacts, real instants, aged-out runs): one feature task, beads-c.
- 2.7#2 (fan-out lead keyed on .final): split.
  - Epic work in the tale: any clan, e.g. epic/bead clans, silently skipped binding. The tale scopes the lead rule to fan-out swarms and journals skips as warnings.
  - DECLINED: explicit SASE clan_lead metadata. Once scoped, only swarms use the rule and they always end in .final. Reopen if a fan-out without .final appears.
- 2.7#4, 2.8#4 (bob-sase decision records): memory task beads-8.
- 2.8#3 (SASE repo metadata lacks store visibility): DECLINED as wish-list. The gh repo view fallback (1-day cache, unknown = public) works, and bob-sase already reads a SASE visibility field if one is added.
- 2.9#1 (bob-plugins fixture ENOENT): beads-d.
- 2.10#1 (install-dev drops non-PyPI plugins): beads-e.
- 2.10#7 (gate $0 sibling lookups): DECLINED, fixed by sase a3d994cc75. Gate creation rejects $0-relative lookups, and the sase_gate skill documents the $0 contract and the failed branch key.
- 2.10#9 (Mac install-dev tail and scheduler restart): DECLINED as a task. It is an operator action: run acei or just install-dev -y from a Mac terminal, then cancel gate custom-949f1d43. install-dev refuses to run inside agents, so this goes to Bryan in the land report.
- 2.10#10 (killing an agent kills its gate decision run): beads-f.

[2026-12-15T15:33:45Z · beads-2.land] LANDED via tale plan:202612/beads2_landing_fixes.md, which fixed the epic-caused gaps and then closed the epic.

LAND VERIFICATION: all 10 phases were verified against plan:202612/bob_sase_agent_identity.md and their commits: sase 5e1b281a63; bob-cli 8e9839b5 623e6bc5 39ed6113 f79b2674; bob-sase a476533 848b27e 97180b4; bob-plugins 0e1378b8; chezmoi 28fb931d; dev 6e70640.

DECISIONS HONORED:
- The repo is public.
- Agents end with a bob-return block.
- Bind raises [ ]/[*] to [/] and leaves [?] alone.
- %a shipped at grammar 49.

INTEGRATION: post-start commits were checked, with no conflicts:
- bob-cli task-instants work, including 749f0383 pinning birth minutes through bind;
- sase a3d994cc75, the gate $0 guard;
- bob-plugins task-instants stamping.

FOLLOW-UP TRIAGE: recorded in note #1 on this bead: new tasks beads-6 through beads-f, a +1 on beads-4, and a DISCOVERED ISSUE on beads-1. The landing fixes added two follow-ups:
- a C4 limitation note on beads-c;
- a new task, beads-g: agent links still leak into Pomodoro agenda text, successor/offer copies, and task-status-cycler's clock label, all outside the landing list.

THIS TALE'S FIXES (every repo committed at turn end by the host):
- A1 bob-cli: the Work Log on childless tasks uses the note's indent unit (dominant_indent_unit, tab fallback). The buggy child_indent_unit is removed. Pomodoro close shares the writer. Tests: 2-space top-level, nested 4-space, tabs, and byte-identical replay.
- A2 bob-cli: new note_tasks::clean_title, which is clean_description plus the agent-link strip for the configured agents.folder. clean_description itself is unchanged, because a project-note offer fallback rebuilds the task's own line from it. clean_title is used for:
  - the merge source copy and merge report/refusal titles;
  - capture-tasks JSON text;
  - close_task_text;
  - clean_split_title;
  - freshness queue[].text.
  The bound line keeps its link and merge still cancels the source. Docs: task-merge.md and agents.md.
- A3 bob-cli: collect_done (bob task archive) calls plan_agent_residence for moved bound roots in the same guarded write, so task: and parent: re-point to the archive note. A missing agent note is a warning, shown in a new additive JSON "warnings" key. Tests cover archive, no-op replay, and the restore round trip. Docs: agents.md residence paragraph and task-archive.md.
- A4 bob-cli: a docs/agents.md "Agent chip" section (labels, the neutral ⋯ no status chip, closed-owner suppression, metadata-cache-only reads) that links the bob-plugins page. Where the plan table differed from the shipped 142m code (running fallback, zero-evidence review, accepted/dropped), the docs follow the code.
- B bob-plugins: a byte-identical 014a-agent-links-twin.js stripAgentLinks, a port of strip_agent_links_in, in block-id-prompt, bob-navigation-hotkeys, and bob-ledger-tools. It is called at the top of:
  - cleanTaskDisplayText (x2);
  - dependencyCleanTaskText;
  - pomodoroClockTaskLabel;
  - promptBlockIdCleanHeadline (x2);
  - freshnessRowFromTask text, which feeds api.freshness and laneWalk.
  The chip fragments 142m/271j/271k are untouched. The bundles were rebuilt and all fragments are ≤1000 lines. The new test file scripts/test-agent-links-strip.cjs has 14 tests, and docs/agent-chips.md states the rule.
- C1 bob-sase: the status footer counts only errors as problems, and warnings separately. The bob row shows the real bob.version glyph. Below 0.10.0, the version check probes bob agents --help and warns only when it names missing verbs. A 0.9.1+17 dev build with every verb reports 0 warnings.
- C2 bob-sase: the README Install section documents the durable-sibling plus `just install-dev --with bob-sase` path and warns about the uv tool install --with git+ and sase plugin install <git-url> pitfalls.
- C3 bob-sase: the fan-out lead rule applies only to FANOUT_TRIBES={research}, or, with no tribe, to a research.<id> clan. Epic and chop clan members now bind. clan_tribe is threaded through LaunchFacts/resolve_launch. The docstring and docs/macro.md are updated.
- C4 bob-sase: sase 0.19.0+573 gives a finally post-step no error (the exception is deferred in a local; workflow_state error is written only after the finally steps). The event stays fixed, the limitation is documented in docs/macro.md, and the sase-side ask is noted on beads-c.

VERIFICATION:
- bob-cli: just check exit 0 (15,916 passed, 0 failed, 6 ignored); just docs-check exit 0; cargo fmt --check OK. Targeted re-run after review: lib 638 passed, cli 78 passed.
- bob-plugins: npm run build:check and validate (12/12) pass; the new test file plus test-ledger-tools-agent-chips 40/40 pass; test:perf 48/48; docs:check pass (449 tests). test:unit: 12403 passed, 12 failed. All 12 failures are the pre-existing beads-d ENOENT on bob-cli fixtures (snooze/marks.json and others), confirmed identical on a clean HEAD worktree.
- bob-sase: sase tool run check passes ruff, ruff format, mypy --strict, and 292 tests at 98.04% coverage.
- beads-3 and beads-4 did not fail this run.
- No vault was touched and bob plugins sync was not run.

EPIC SYMBOLS: none (sase bead epic-symbols beads-2).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [beads-2.1](beads-2.1.md) | Scheme guard for bug external refs (sase) | ✓ closed | small | 2026-12-14 | 1 | 0 |
| [beads-2.10](beads-2.10.md) | Install, document, and smoke-test the loop (chezmoi + dev) | ✓ closed | small | 2026-12-14 | 1 | 2 |
| [beads-2.2](beads-2.2.md) | Reserve the | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.3](beads-2.3.md) | Read-only bob agents requests contract (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.4](beads-2.4.md) | Agent note species and bob agents update/list/show (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.5](beads-2.5.md) | Line-borne agent link writer (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.6](beads-2.6.md) | Create bobs-org/bob-sase and its bob client (new repo) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.7](beads-2.7.md) | The #bob(\<locator\>) macro (bob-sase) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.8](beads-2.8.md) | sase bob bind, refresh, and scan --dry-run (bob-sase) | ✓ closed | medium | 2026-12-14 | 1 | 0 |
| [beads-2.9](beads-2.9.md) | Agent chip and glyph in Obsidian (bob-plugins) | ✓ closed | medium | 2026-12-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["beads-2: Bob → SASE agent loop, epic 1: named agents on Bob tasks [closed]"]
    n1["beads-2.1: Scheme guard for bug external refs (sase) [closed]"]
    n2["beads-2.10: Install, document, and smoke-test the loop (chezmoi + dev) [closed]"]
    n3["beads-2.2: Reserve the [closed]"]
    n4["beads-2.3: Read-only bob agents requests contract (bob-cli) [closed]"]
    n5["beads-2.4: Agent note species and bob agents update/list/show (bob-cli) [closed]"]
    n6["beads-2.5: Line-borne agent link writer (bob-cli) [closed]"]
    n7["beads-2.6: Create bobs-org/bob-sase and its bob client (new repo) [closed]"]
    n8["beads-2.7: The #bob(&lt;locator&gt;) macro (bob-sase) [closed]"]
    n9["beads-2.8: sase bob bind, refresh, and scan --dry-run (bob-sase) [closed]"]
    n10["beads-2.9: Agent chip and glyph in Obsidian (bob-plugins) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n2
    n3 -.-> n4
    n4 -.-> n6
    n5 -.-> n6
    n5 -.-> n10
    n6 -.-> n8
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n2
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-2.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.1/README.md) | [beads-2.1](beads-2.1.md) | 0 |
| [bbugyi200.athena.beads-2.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.10/README.md) | [beads-2.10](beads-2.10.md) | 2 |
| [bbugyi200.athena.beads-2.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.2/README.md) | [beads-2.2](beads-2.2.md) | 0 |
| [bbugyi200.athena.beads-2.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md) | [beads-2.3](beads-2.3.md) | 0 |
| [bbugyi200.athena.beads-2.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md) | [beads-2.4](beads-2.4.md) | 0 |
| [bbugyi200.athena.beads-2.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.5/README.md) | [beads-2.5](beads-2.5.md) | 0 |
| [bbugyi200.athena.beads-2.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.6.md) | [beads-2.6](beads-2.6.md) | 0 |
| [bbugyi200.athena.beads-2.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md) | [beads-2.7](beads-2.7.md) | 0 |
| [bbugyi200.athena.beads-2.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.8/README.md) | [beads-2.8](beads-2.8.md) | 0 |
| [bbugyi200.athena.beads-2.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.9/README.md) | [beads-2.9](beads-2.9.md) | 0 |
| [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) | [beads-2](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev | [`6e70640`](https://github.com/bbugyi200/dev/commit/6e706407f86704a595969cc6e2b468c9d0a20287) | docs(readme): bind dev.md tasks to agents with the #bob macro | [beads-2.10](beads-2.10.md) | 2026-12-15 03:40:31 EST |
| chezmoi | [`chezmoi@28fb931`](https://github.com/bbugyi200/dotfiles/commit/28fb931d8c7a2fff51d97f039e7b66ba40c6247c) | feat(sase): seed bob\_sase config and link bob-sase as a plugin sibling | [beads-2.10](beads-2.10.md) | 2026-12-15 03:40:51 EST |
| dev--plans | [`dev--plans@8bbc686`](https://github.com/bbugyi200/dev--plans/commit/8bbc68608911bbe468bd3b08a15988c3fbf45bab) | chore(plans): mark bob\_sase\_agent\_identity done after landing beads-2 | [beads-2](README.md) | 2026-12-15 10:35:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1n0--code][1] | subtask-1 rename precondition | 1 |
| read-by | [agent:beads-2.10][2] | Need sibling phase notes (repo state, follow-ups) to plan rollout | 1 |
| read-by | [agent:beads-2.3][3] | Check epic notes for agents-requests coordination | 1 |
| read-by | [agent:beads-2.4][4] | Check sibling phase statuses for coordination on bob agents noun | 1 |
| read-by | [agent:beads-2.7][5] | Check later phases that the macro docs refer to (sase bob bind/refresh) | 1 |
| read-by | [agent:beads-2.9][6] | Check sibling phase status and notes for context on agent-chip | 1 |
| read-by | [agent:j1][7] | Confirm when Epic 1 of the Bob-SASE loop closed | 1 |
| read-by | [agent:research.9e.cdx][8] | Identify the current epic and its successor roadmap | 2 |
| read-by | [agent:research.9e.cld][9] | Understand beads-2 epic to research follow-on epics | 1 |
| read-by | [agent:research.9e.final][10] | Consolidated research: fresh status snapshot of epic 1 phases | 1 |
| read-by | [agent:research.9e.gem][11] | Understand epic 1 (beads-2) and the roadmap of planned epics after it | 1 |
| read-by | [agent:research.9e.grk][12] | Need full epic bead state, children, notes, and land assignment for readiness | 1 |
| read-by | [agent:research.9e.mus][13] | Research post-beads-2 epics: need epic scope and phases | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.1n0.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.10.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.7/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.beads-2.9/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.j1/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cdx/README.md
[9]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.cld/README.md
[10]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.final/README.md
[11]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.gem/README.md
[12]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.grk/README.md
[13]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.9e.mus/README.md

<!-- sase:referenced-by:end -->
