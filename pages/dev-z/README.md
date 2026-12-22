# Bead: dev-z — Migrate Bob tasks from #agent\_\* tags to task-owned sase blocks

[Bead Pages](../README.md) / dev-z

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.land`
**Created:** 2026-12-19 15:50:05 EST · **Closed:** 2026-12-22 01:25:43 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_macro_code_blocks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md

<!-- sase:links:end -->

## Description

Retire #agent_plan and #agent_research in favor of plain #agent plus a reusable Zone 3 sase code block with resident sase lsp parity across Obsidian and Bob Mac Capture, declarative task_dispatch compilation with {{ bead_id }} and +project overrides, and scoped Snipstop expansion.

## Notes

[2026-12-20T11:00:54Z · dev-z.2.1.land] DISCOVERED ISSUE: Refresh all 9 bob-plugins vector mirrors updated by dev-z.2.1 (proposed by dev-z.2.1.2 #1) — all four req_instants and task_reqs copies in block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys, and task-status-cycler, plus the bob-ledger-tools task_anatomy copy, matched pre-epic bob-cli 8dd9c34d byte for byte before dev-z.2.1 updated tests/fixtures/req_instants/vectors.json (RF2), tests/fixtures/task_reqs/{vectors,layout,writes}.json (RQ6, RQ29-31, RL76-86, RW100-108), and tests/fixtures/task_anatomy/vectors.json (TA13, TA25-30) in bob-cli@050bd1a0. Phase 4a (dev-z.4) must refresh all nine mirrors from landed bob-cli@050bd1a0 and run the JavaScript tests across all four plugins alongside the plugin scanner/anatomy updates.

[2026-12-20T23:02:10Z · dev-z.4.1.land] DISCOVERED ISSUE: the canonical Zone 3 code-bracket glyph path does not draw a separated < >. It came from dev-z.2 (bob-cli-foundation) and is handed off in the dev-z.4 note: M10 3.5 5.5 8l4.5 4.5 M6 3.5l4.5 4.5L6 12.5. Its '<' spans x=5.5-10 and its '>' spans x=6-10.5 in the 16-unit viewBox, so the strokes cross and look like a diamond at 0.95em in real Obsidian. Proposed by dev-z.4.1.3 (note 1); the dev-z.4.1 land agent rechecked the geometry from the path. bob-ledger-tools renders the exact prescribed path with stroke-width 1.75, and bob-cli docs carry the same path as the contract. A fix should update the bob-cli contract and every consumer together (bob-ledger-tools anatomy marks, and bob-sase card header plus Bob Mac Capture dev-z.5 if they adopt it). Left for the dev-z land agent and design owner.

[2026-12-22T06:05:06Z · dev-z.land] LANDING AUDIT (dev-z.land). One epic-caused defect remains, the bracket glyph from note 2. A tale fixes it and closes this epic.

VERIFIED
- Read all 6 phases, their 6 child epics and the 54 phases below them, plus nested epic dev-z.1.1.11. All are closed.
- One NO COMMIT note exists: dev-z.1.1.1, incomplete. Its rerun committed sase-core 98f2474e, so it is settled.
- Source matches the phase text: analyze_sase_block and task_dispatch in sase-core and sase, no work_research.py, Zone 3 and the retired-tag refusals in bob-cli, block checks in sase-bob, bob-sase, the Mac preload code, and chezmoi's sync entry and forw fix.
- Decisions hold: bare fences, sase-scoped snippets, inline short cards, individual gates for $(...), and both bob-cli decision records.
- Note 1 is resolved. All 14 req_instants, task_reqs, task_anatomy and task_line_tags mirrors in bob-plugins are byte-identical to bob-cli a82ee82e.
- bob-plugins 5b6fb996, which the dev-z.6.1 lander had not run: 13,389 unit tests pass and 1 fails; 55 of 56 perf tests pass. Both failures start at d838d338 (bob-cli-122.4), not here.
- sase-bob CI at 8241452 has the same 24 failures as at 4061216, so the newest dispatch commit added none. dev-15 and dev-1m cover the causes the dev-z.6.1 lander attributed. sase Master Gate is green at ea3c6208.
- No epic-symbol entries and no parent bead.

INTEGRATION
- Reviewed commits since the epic started in all eight repositories. The only conflict was the public guide 202612/sase_blocks_user_guide.md. It still said the old tags work, described a fixed Mac hint bug, and listed the old refusal code, requests schema and %dispatch. Corrected in this turn.

FOLLOW-UPS
- dev-z.2 note 1, two parts, both reproduced: dev-1o (false overlap between strands of one web, small bug) and dev-1p (memory decisions for another repository, large feature).
- New dev-1q: cabinets fallback paint test flakes under load. It predates this epic.
- bob-sase bundle ceiling and the task-structure perf case: declined here. bob-cli-122.9 already proposed both, and my bisect is on bob-cli-122.
- Every other proposal was settled by its child epic's lander. I checked those outcomes and changed none.

[2026-12-22T06:25:43Z · dev-z.land--code] Landed. Note 1 (vector mirrors) was verified by the lander in note 3. Note 2 (glyph) is fixed here: the bracket path is now M6 3.5 1.5 8l4.5 4.5 M10 3.5l4.5 4.5L10 12.5 in bob-cli docs/task-anatomy.md and the task-owned-sase-blocks decision record, in Ledger Tools 1.190.1, and in the bob-sase 0.2.2 card, which now draws it as one path.

New tests: the two brackets must not touch, and the card must match the stylesheet. Both fail on the old path.

Ran:
- bob-plugins unit suite: 13,376 pass, 1 fails (the known bob-sase bundle ceiling, now 92,976 bytes). test-ledger-tools-task-tags ran separately: 17 pass.
- Perf suite: 55 of 56 pass. The failure is the known task-structure providers case.
- build:check, docs:check, bob-cli just docs-check and git diff --check: pass.
- test:e2e:sase in real Obsidian: pass.
- Task-anatomy e2e: Reading view passes. The four Live Preview anatomy cases time out, and the two in the look group also do on unmodified 5b6fb996. The cause is d838d338, recorded on bob-cli-122 note 8. With that one line fixed in a scratch copy, all 12 cases pass.
- Looked at light and dark screenshots in both views (Live Preview from the scratch copy): the mark reads as < >.

Deployed both plugins to the athena vault with no -F. The mark changes after Obsidian restarts.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-z.1](dev-z.1.md) | SASE core language, LSP context, static analyzer, and task\_dispatch compilation | ✓ closed | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.2](dev-z.2.md) | Bob CLI container fence scanner, Zone 3 SaseBlock anatomy, requests v2, write guard, capture rev 52, and glossary | ✓ closed | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.3](dev-z.3.md) | sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout | ✓ closed | large | 2026-12-19 | 1 | 0 |
| [dev-z.4](dev-z.4.md) | Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and chezmoi config | ✓ closed | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.5](dev-z.5.md) | Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop | ✓ closed | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.6](dev-z.6.md) | Dry-run vault migration and hard retirement of #agent\_plan and #agent\_research | ✓ closed | large | 2026-12-19 | 1 | 0 |

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) | [dev-z.1](dev-z.1.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.11.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md) | [dev-z.1.1.11](dev-z.1.1.11.md) | 1 |
| [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) | [dev-z.2](dev-z.2.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md) | [dev-z.2.1](dev-z.2.1.md) | 1 |
| [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) | [dev-z.3](dev-z.3.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md) | [dev-z.3.1.1](dev-z.3.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md) | [dev-z.3.1.2](dev-z.3.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.3/README.md) | [dev-z.3.1.3](dev-z.3.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.4/README.md) | [dev-z.3.1.4](dev-z.3.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.land/README.md) | [dev-z.3.1](dev-z.3.1.md) | 1 |
| [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.md) | [dev-z.4](dev-z.4.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.1.md) | [dev-z.4.1.1](dev-z.4.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.10](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.10.md) | [dev-z.4.1.10](dev-z.4.1.10.md) | 1 |
| [bbugyi200.athena.dev-z.4.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.2.md) | [dev-z.4.1.2](dev-z.4.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.3.md) | [dev-z.4.1.3](dev-z.4.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.4.md) | [dev-z.4.1.4](dev-z.4.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.5.md) | [dev-z.4.1.5](dev-z.4.1.5.md) | 1 |
| [bbugyi200.athena.dev-z.4.1.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.6.md) | [dev-z.4.1.6](dev-z.4.1.6.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.7.md) | [dev-z.4.1.7](dev-z.4.1.7.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.8](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.8.md) | [dev-z.4.1.8](dev-z.4.1.8.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.9](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.9.md) | [dev-z.4.1.9](dev-z.4.1.9.md) | 0 |
| [bbugyi200.athena.dev-z.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.4.1.land/README.md) | [dev-z.4.1](dev-z.4.1.md) | 1 |
| [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.md) | [dev-z.5](dev-z.5.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.1.md) | [dev-z.5.1.1](dev-z.5.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.2.md) | [dev-z.5.1.2](dev-z.5.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.3.md) | [dev-z.5.1.3](dev-z.5.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.4.md) | [dev-z.5.1.4](dev-z.5.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.5.1.5/README.md) | [dev-z.5.1.5](dev-z.5.1.5.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.6.md) | [dev-z.5.1.6](dev-z.5.1.6.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.7.md) | [dev-z.5.1.7](dev-z.5.1.7.md) | 0 |
| [bbugyi200.athena.dev-z.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md) | [dev-z.5.1](dev-z.5.1.md) | 1 |
| [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.md) | [dev-z.6](dev-z.6.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.1.1.md) | [dev-z.6.1.1](dev-z.6.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.10/README.md) | [dev-z.6.1.10](dev-z.6.1.10.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.2/README.md) | [dev-z.6.1.2](dev-z.6.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.3/README.md) | [dev-z.6.1.3](dev-z.6.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.4/README.md) | [dev-z.6.1.4](dev-z.6.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.5/README.md) | [dev-z.6.1.5](dev-z.6.1.5.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.6/README.md) | [dev-z.6.1.6](dev-z.6.1.6.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.7/README.md) | [dev-z.6.1.7](dev-z.6.1.7.md) | 1 |
| [bbugyi200.athena.dev-z.6.1.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.8/README.md) | [dev-z.6.1.8](dev-z.6.1.8.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.9](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.6.1.9.md) | [dev-z.6.1.9](dev-z.6.1.9.md) | 0 |
| [bbugyi200.athena.dev-z.6.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md) | [dev-z.6.1](dev-z.6.1.md) | 1 |
| [bbugyi200.athena.dev-z.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md) | [dev-z](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@35ea3b8`](https://github.com/bbugyi200/dev--plans/commit/35ea3b8b328c072b253a759bc5ea0b9d2982e21f) | docs(plans): mark task\_block\_dispatch and landing\_fixes plans done (dev-z.1.1.11, dev-z.1.1) | [dev-z.1.1.11](dev-z.1.1.11.md) | 2026-12-20 00:57:03 EST |
| dev--plans | [`dev--plans@15e1516`](https://github.com/bbugyi200/dev--plans/commit/15e15164857836199ceaf3046ee86671ece24569) | docs(plans): mark bob-cli SASE block epic and landing-fixes done | [dev-z.2.1](dev-z.2.1.md) | 2026-12-20 06:41:51 EST |
| dev--plans | [`dev--plans@5dd8cda`](https://github.com/bbugyi200/dev--plans/commit/5dd8cdaed0677009683e443e4057dab0c0891251) | docs(plans): mark the sase-bob bridge epic and its landing tale done | [dev-z.3.1](dev-z.3.1.md) | 2026-12-20 14:08:06 EST |
| chezmoi | [`chezmoi@0deea0d`](https://github.com/bbugyi200/dotfiles/commit/0deea0d7f9a7f0b1bb3ae6687fc98f7681ed6b5b) | feat(bob): include bob-sase in plugin sync | [dev-z.4.1.5](dev-z.4.1.5.md) | 2026-12-20 15:12:02 EST |
| chezmoi | [`chezmoi@35e962f`](https://github.com/bbugyi200/dotfiles/commit/35e962f7d3fe06d55713b971f49e71045592de71) | fix(snipstop): correct forw and enable Tab for all 17 sase triggers | [dev-z.4.1.10](dev-z.4.1.10.md) | 2026-12-20 17:03:38 EST |
| dev--plans | [`dev--plans@4b179b3`](https://github.com/bbugyi200/dev--plans/commit/4b179b363ba32a8d41650684036bfa3f91a10809) | chore(plans): mark obsidian\_sase\_surfaces and dev\_z41\_landing done (dev-z.4.1) | [dev-z.4.1](dev-z.4.1.md) | 2026-12-21 05:43:00 EST |
| dev--plans | [`dev--plans@b33726e`](https://github.com/bbugyi200/dev--plans/commit/b33726e66205e95e4450ff446a1fe24df0406721) | chore(plans): mark mac\_capture\_sase\_blocks done (dev-z.5.1) | [dev-z.5.1](dev-z.5.1.md) | 2026-12-21 07:20:09 EST |
| chezmoi | [`chezmoi@0c9bd31`](https://github.com/bbugyi200/dotfiles/commit/0c9bd315d71cb8635cdc067dd55aa178466a5e86) | feat(bob): drop retired agent\_plan and agent\_research capture tags | [dev-z.6.1.7](dev-z.6.1.7.md) | 2026-12-21 13:19:00 EST |
| dev--plans | [`dev--plans@b278d4d`](https://github.com/bbugyi200/dev--plans/commit/b278d4df49ed744b28c5e93e493f97583365d21a) | chore(plans): mark retire\_bob\_agent\_tags done after dev-z.6.1 landing | [dev-z.6.1](dev-z.6.1.md) | 2026-12-22 00:38:25 EST |
| dev--research | [`dev--research@0e5dcf2`](https://github.com/bbugyi200/dev--research/commit/0e5dcf2c13cbac1dfe507740dc830c1bc761af89) | docs(research): update the SASE block guide for the retired agent tags (dev-z) | [dev-z](README.md) | 2026-12-22 01:06:29 EST |
| dev--plans | [`dev--plans@159e428`](https://github.com/bbugyi200/dev--plans/commit/159e4281b8471d36080df3f2f0f727f4c0e02fc1) | chore(plans): mark the SASE macro code blocks plan done | [dev-z](README.md) | 2026-12-22 01:27:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1p7][1] | Analyze whether epic dev-z conflicts with bob-cli-11d | 1 |
| read-by | [agent:dev-z.1.1.11.land][2] | Confirm containing legend epic dev-z remains open for its land agent | 2 |
| read-by | [agent:dev-z.1.1.3][3] | Need legend DECISIONS that bind this child epic | 1 |
| read-by | [agent:dev-z.1.1.4][4] | Need ancestor DECISIONS that constrain block-api | 2 |
| read-by | [agent:dev-z.1.1.8][5] | Need legend DECISIONS that bind swarm-template | 1 |
| read-by | [agent:dev-z.2.1.3][6] | Check ancestor epic DECISIONS | 1 |
| read-by | [agent:dev-z.2.1.9][7] | Check root epic DECISIONS | 1 |
| read-by | [agent:dev-z.2.1.land--code][8] | Confirm legend epic remains open and untouched | 1 |
| read-by | [agent:dev-z.4.1.land][9] | Confirm the glyph DISCOVERED ISSUE note from the dev-z.4.1 landing | 1 |
| read-by | [agent:dev-z.5.1.land--code][10] | Confirm legend was not closed by the epic close | 1 |
| read-by | [agent:dev-z.6.1.land][11] | Need the parent epic decisions and open children | 1 |
| read-by | [agent:dev-z.land][12] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:k5][13] | Context for researching sase blocks user guide | 1 |
| read-by | [agent:k5--review][13] | Verify rollout status, migration and current Mac preload issue for the public user guide | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.8/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.9/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md
[9]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.4.1.land.md
[10]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.5.1.land.md
[11]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6.1.land/README.md
[12]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.land.md
[13]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.k5.md

<!-- sase:referenced-by:end -->
