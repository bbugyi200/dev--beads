# Bead: dev-z — Migrate Bob tasks from #agent\_\* tags to task-owned sase blocks

[Bead Pages](../README.md) / dev-z

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.land`
**Created:** 2026-12-19 15:50:05 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/sase_macro_code_blocks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md

<!-- sase:links:end -->

## Description

Retire #agent_plan and #agent_research in favor of plain #agent plus a reusable Zone 3 sase code block with resident sase lsp parity across Obsidian and Bob Mac Capture, declarative task_dispatch compilation with {{ bead_id }} and +project overrides, and scoped Snipstop expansion.

## Notes

[2026-12-20T11:00:54Z · dev-z.2.1.land] DISCOVERED ISSUE: Refresh all 9 bob-plugins vector mirrors updated by dev-z.2.1 (proposed by dev-z.2.1.2 #1) — all four req_instants and task_reqs copies in block-id-prompt, bob-ledger-tools, bob-navigation-hotkeys, and task-status-cycler, plus the bob-ledger-tools task_anatomy copy, matched pre-epic bob-cli 8dd9c34d byte for byte before dev-z.2.1 updated tests/fixtures/req_instants/vectors.json (RF2), tests/fixtures/task_reqs/{vectors,layout,writes}.json (RQ6, RQ29-31, RL76-86, RW100-108), and tests/fixtures/task_anatomy/vectors.json (TA13, TA25-30) in bob-cli@050bd1a0. Phase 4a (dev-z.4) must refresh all nine mirrors from landed bob-cli@050bd1a0 and run the JavaScript tests across all four plugins alongside the plugin scanner/anatomy updates.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-z.1](dev-z.1.md) | SASE core language, LSP context, static analyzer, and task\_dispatch compilation | ✓ closed | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.2](dev-z.2.md) | Bob CLI container fence scanner, Zone 3 SaseBlock anatomy, requests v2, write guard, capture rev 52, and glossary | ✓ closed | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.3](dev-z.3.md) | sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout | ✓ closed | large | 2026-12-19 | 1 | 0 |
| [dev-z.4](dev-z.4.md) | Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and chezmoi config | ◐ in_progress | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.5](dev-z.5.md) | Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop | ◐ in_progress | xlarge | 2026-12-19 | 1 | 0 |
| [dev-z.6](dev-z.6.md) | Dry-run vault migration and hard retirement of #agent\_plan and #agent\_research | ◐ in_progress | large | 2026-12-19 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["dev-z: Migrate Bob tasks from #agent_* tags to task-owned sase blocks [in_progress]"]
    n1["dev-z.1: SASE core language, LSP context, static analyzer, and task_dispatch compilation [closed]"]
    n2["dev-z.1.1: Compile task-owned SASE blocks into bead-bound launches [closed]"]
    n3["dev-z.1.1.1: Add bead-aware Jinja assistance to the Rust editor [closed]"]
    n4["dev-z.1.1.10: Connect declared swarms to task preflight and launch [closed]"]
    n5["dev-z.1.1.11: Fix block-scan, block-analysis and host-compile gaps left by the task block dispatch epic [closed]"]
    n6["dev-z.1.1.11.1: Fix block scan payloads, call validation and override diagnostics in sase-core [closed]"]
    n7["dev-z.1.1.11.2: Re-pin sase to the fixed core and validate task_dispatch through it [closed]"]
    n8["dev-z.1.1.11.3: Align bead-work block compilation with the analyzer and lock rendered controls [closed]"]
    n9["dev-z.1.1.2: Validate and retain task_dispatch in Rust [closed]"]
    n10["dev-z.1.1.3: Scan executable block syntax and preserve source ranges [closed]"]
    n11["dev-z.1.1.4: Resolve block semantics and publish analyze_sase_block [closed]"]
    n12["dev-z.1.1.5: Isolate block scope and project catalogs per LSP document [closed]"]
    n13["dev-z.1.1.6: Keep fenced separators inert throughout bead launch [closed]"]
    n14["dev-z.1.1.7: Pin landed core and carry dispatch metadata into the host [closed]"]
    n15["dev-z.1.1.8: Render bead-bound research identities and delivery in the template [closed]"]
    n16["dev-z.1.1.9: Compile single-worker blocks and expose the Python analysis API [closed]"]
    n17["dev-z.2: Bob CLI container fence scanner, Zone 3 SaseBlock anatomy, requests v2, write guard, capture rev 52, and glossary [closed]"]
    n18["dev-z.2.1: Give Bob tasks one reusable SASE block and protect it across reads and writes [closed]"]
    n19["dev-z.2.1.1: Scan physical Markdown lines and assign fence ownership [closed]"]
    n20["dev-z.2.1.10: Plan capture writes and return the original target for editing [closed]"]
    n21["dev-z.2.1.11: Publish capture grammar 52 and test the client contract [closed]"]
    n22["dev-z.2.1.12: Coordinate Bob CLI memory publication and verify the result [closed]"]
    n23["dev-z.2.1.2: Give task readers the same view of literal content [closed]"]
    n24["dev-z.2.1.3: Protect task recipes during signed Markdown writes [closed]"]
    n25["dev-z.2.1.4: Version agent requests and bind claims to the exact recipe [closed]"]
    n26["dev-z.2.1.5: Register the SASE block as a single child in the third writer zone [closed]"]
    n27["dev-z.2.1.6: Write bare fences and normalize them safely in tidy [closed]"]
    n28["dev-z.2.1.7: Keep recipes on the right task during move, archive and split [closed]"]
    n29["dev-z.2.1.8: Resolve recipe ownership before copying merge payloads [closed]"]
    n30["dev-z.2.1.9: Isolate raw capture payloads before parsing Bob markers [closed]"]
    n31["dev-z.3: sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout [closed]"]
    n32["dev-z.3.1: sase-bob sase_block reader, static exposure checks, $(...) gate, and dual-read rollout [closed]"]
    n33["dev-z.3.1.1: Upgrade BobClient v2 requests, SaseBlock models, bob bead fields, and analyzer adapter [closed]"]
    n34["dev-z.3.1.2: Add sase_block static analysis, +project override, dynamic stores, and exposure checks [closed]"]
    n35["dev-z.3.1.3: Persist sase_block on beads, gate $(...) confirmation, and verify digests at launch [closed]"]
    n36["dev-z.3.1.4: Add real-binary E2E and privacy proofs for sase_block dispatch and update docs [closed]"]
    n37["dev-z.4: Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and chezmoi config [in_progress]"]
    n38["dev-z.5: Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop [in_progress]"]
    n39["dev-z.6: Dry-run vault migration and hard retirement of #agent_plan and #agent_research [in_progress]"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n2 --> n5
    n5 --> n6
    n5 --> n7
    n5 --> n8
    n2 --> n9
    n2 --> n10
    n2 --> n11
    n2 --> n12
    n2 --> n13
    n2 --> n14
    n2 --> n15
    n2 --> n16
    n0 --> n17
    n17 --> n18
    n18 --> n19
    n18 --> n20
    n18 --> n21
    n18 --> n22
    n18 --> n23
    n18 --> n24
    n18 --> n25
    n18 --> n26
    n18 --> n27
    n18 --> n28
    n18 --> n29
    n18 --> n30
    n0 --> n31
    n31 --> n32
    n32 --> n33
    n32 --> n34
    n32 --> n35
    n32 --> n36
    n0 --> n37
    n0 --> n38
    n0 --> n39
    n1 -.-> n31
    n3 -.-> n12
    n6 -.-> n7
    n7 -.-> n8
    n9 -.-> n10
    n10 -.-> n11
    n11 -.-> n12
    n12 -.-> n14
    n13 -.-> n14
    n14 -.-> n15
    n14 -.-> n16
    n15 -.-> n4
    n16 -.-> n4
    n17 -.-> n31
    n19 -.-> n23
    n20 -.-> n21
    n21 -.-> n22
    n23 -.-> n24
    n23 -.-> n25
    n24 -.-> n26
    n25 -.-> n26
    n26 -.-> n27
    n26 -.-> n30
    n27 -.-> n20
    n27 -.-> n28
    n28 -.-> n29
    n29 -.-> n20
    n30 -.-> n20
    n31 -.-> n37
    n31 -.-> n38
    n33 -.-> n34
    n34 -.-> n35
    n35 -.-> n36
    n37 -.-> n39
    n38 -.-> n39
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-z.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.md) | [dev-z.1](dev-z.1.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.1.md) | [dev-z.1.1.1](dev-z.1.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.10/README.md) | [dev-z.1.1.10](dev-z.1.1.10.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.11.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.1/README.md) | [dev-z.1.1.11.1](dev-z.1.1.11.1.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.11.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.2/README.md) | [dev-z.1.1.11.2](dev-z.1.1.11.2.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.11.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.3/README.md) | [dev-z.1.1.11.3](dev-z.1.1.11.3.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.11.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md) | [dev-z.1.1.11](dev-z.1.1.11.md) | 1 |
| [bbugyi200.athena.dev-z.1.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.2/README.md) | [dev-z.1.1.2](dev-z.1.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.3/README.md) | [dev-z.1.1.3](dev-z.1.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.4/README.md) | [dev-z.1.1.4](dev-z.1.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.5/README.md) | [dev-z.1.1.5](dev-z.1.1.5.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.6/README.md) | [dev-z.1.1.6](dev-z.1.1.6.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.7.md) | [dev-z.1.1.7](dev-z.1.1.7.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.8/README.md) | [dev-z.1.1.8](dev-z.1.1.8.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.9/README.md) | [dev-z.1.1.9](dev-z.1.1.9.md) | 0 |
| [bbugyi200.athena.dev-z.1.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.1.1.land.md) | [dev-z.1.1](dev-z.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.md) | [dev-z.2](dev-z.2.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.1/README.md) | [dev-z.2.1.1](dev-z.2.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.10](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.10/README.md) | [dev-z.2.1.10](dev-z.2.1.10.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.11](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.11.md) | [dev-z.2.1.11](dev-z.2.1.11.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.12](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.12.md) | [dev-z.2.1.12](dev-z.2.1.12.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.2/README.md) | [dev-z.2.1.2](dev-z.2.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md) | [dev-z.2.1.3](dev-z.2.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.4/README.md) | [dev-z.2.1.4](dev-z.2.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.5/README.md) | [dev-z.2.1.5](dev-z.2.1.5.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.6/README.md) | [dev-z.2.1.6](dev-z.2.1.6.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.7/README.md) | [dev-z.2.1.7](dev-z.2.1.7.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.8/README.md) | [dev-z.2.1.8](dev-z.2.1.8.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.9/README.md) | [dev-z.2.1.9](dev-z.2.1.9.md) | 0 |
| [bbugyi200.athena.dev-z.2.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md) | [dev-z.2.1](dev-z.2.1.md) | 1 |
| [bbugyi200.athena.dev-z.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.3.md) | [dev-z.3](dev-z.3.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.1/README.md) | [dev-z.3.1.1](dev-z.3.1.1.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.2/README.md) | [dev-z.3.1.2](dev-z.3.1.2.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.3/README.md) | [dev-z.3.1.3](dev-z.3.1.3.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.4/README.md) | [dev-z.3.1.4](dev-z.3.1.4.md) | 0 |
| [bbugyi200.athena.dev-z.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.3.1.land/README.md) | [dev-z.3.1](dev-z.3.1.md) | 1 |
| [bbugyi200.athena.dev-z.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.4/README.md) | [dev-z.4](dev-z.4.md) | 0 |
| [bbugyi200.athena.dev-z.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.5/README.md) | [dev-z.5](dev-z.5.md) | 0 |
| [bbugyi200.athena.dev-z.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.6/README.md) | [dev-z.6](dev-z.6.md) | 0 |
| [bbugyi200.athena.dev-z.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.land/README.md) | [dev-z](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@35ea3b8`](https://github.com/bbugyi200/dev--plans/commit/35ea3b8b328c072b253a759bc5ea0b9d2982e21f) | docs(plans): mark task\_block\_dispatch and landing\_fixes plans done (dev-z.1.1.11, dev-z.1.1) | [dev-z.1.1.11](dev-z.1.1.11.md) | 2026-12-20 00:57:03 EST |
| dev--plans | [`dev--plans@15e1516`](https://github.com/bbugyi200/dev--plans/commit/15e15164857836199ceaf3046ee86671ece24569) | docs(plans): mark bob-cli SASE block epic and landing-fixes done | [dev-z.2.1](dev-z.2.1.md) | 2026-12-20 06:41:51 EST |
| dev--plans | [`dev--plans@5dd8cda`](https://github.com/bbugyi200/dev--plans/commit/5dd8cdaed0677009683e443e4057dab0c0891251) | docs(plans): mark the sase-bob bridge epic and its landing tale done | [dev-z.3.1](dev-z.3.1.md) | 2026-12-20 14:08:06 EST |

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

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.1p7/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.11.land/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.3/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.4/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.1.1.8/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.3/README.md
[7]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-z.2.1.9/README.md
[8]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-z.2.1.land.md

<!-- sase:referenced-by:end -->
