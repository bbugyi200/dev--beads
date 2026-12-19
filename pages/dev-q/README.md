# Bead: dev-q — Complete the Snipstop migration across SASE, Bob Mac Capture, and Neovim

[Bead Pages](../README.md) / dev-q

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.land`
**Created:** 2026-12-18 09:48:42 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/snipstop_migration_umbrella.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md

<!-- sase:links:end -->

## Description

One shared ~/.config/snipstop/snippets.yml catalog powers SASE, Bob Mac Capture, and Neovim LuaSnip with zero snippet downtime; three parallel xlarge child epics land tested, inert code unattended and four cumulative rollout gates own every host install and live chezmoi cutover

## Notes

[2026-12-18T18:05:48Z · dev-q.5.1.land] DISCOVERED ISSUE: dev-q.5.1.2 #1 proposed reviewing six historical Lua/SASE differences as dev-q.9 activates file:explicit:13527bd5a12da2e624e20801. At chezmoi 5281141a, comparing the 30 removed LuaSnip text and insert node sequences with both the dev-q.2 seed and the composed export confirms one default becomes bare, one layout drops two defaults and other stops, and four other prose bodies differ. Removing the Lua copies makes the shared versions authoritative in Neovim. Carry this content choice in the rollout review and closing report. No independent task or change to the seed. Any deliberate reconciliation should preserve a single catalog and private content hygiene.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-q.1](dev-q.1.md) | Contract · wait for dev-p, harden snipstop-core, and freeze contract manifest | ✓ closed | medium | 2026-12-18 | 1 | 0 |
| [dev-q.2](dev-q.2.md) | Go live 1 · install snipstop and seed additive snippets.yml | ✓ closed | small | 2026-12-18 | 1 | 0 |
| [dev-q.3](dev-q.3.md) | Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core | ✓ closed | xlarge | 2026-12-18 | 1 | 0 |
| [dev-q.4](dev-q.4.md) | Epic 2 · integrate snipstop into bob-mac-capture (Swift and AppKit) | ✓ closed | xlarge | 2026-12-18 | 1 | 0 |
| [dev-q.5](dev-q.5.md) | Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover | ✓ closed | xlarge | 2026-12-18 | 1 | 0 |
| [dev-q.6](dev-q.6.md) | Public links · publish synthetic public research edition and reciprocal links | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [dev-q.7](dev-q.7.md) | Go live 2 · upgrade SASE onto snipstop and retire ace.snippets | ✓ closed | medium | 2026-12-18 | 1 | 0 |
| [dev-q.8](dev-q.8.md) | Go live 3 · sign and install Bob Mac Capture with snipstop on Mac | ✓ closed | small | 2026-12-18 | 1 | 0 |
| [dev-q.9](dev-q.9.md) | Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["dev-q: Complete the Snipstop migration across SASE, Bob Mac Capture, and Neovim [in_progress]"]
    n1["dev-q.1: Contract · wait for dev-p, harden snipstop-core, and freeze contract manifest [closed]"]
    n2["dev-q.2: Go live 1 · install snipstop and seed additive snippets.yml [closed]"]
    n3["dev-q.3: Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core [closed]"]
    n4["dev-q.3.1: Cut over sase-core, sase, and sase-nvim onto snipstop-core [closed]"]
    n5["dev-q.3.1.1: Embed snipstop-core and replace sase-core snippet engine [closed]"]
    n6["dev-q.3.1.2: Cut over Rust loaders and sase-macro-lsp onto snipstop-core [closed]"]
    n7["dev-q.3.1.3: Cut over sase Python catalog, session, CLI, and sase doctor [closed]"]
    n8["dev-q.3.1.4: Add TUI Scope toggle, capability badges, and conflict/retry UX [closed]"]
    n9["dev-q.3.1.5: Update sase docs, cut over sase-nvim smoke tests, and prove parity [closed]"]
    n10["dev-q.3.1.6: Fix remaining sase-core and sase cutover defects for dev-q.3.1 [closed]"]
    n11["dev-q.3.1.6.1: Fix sase-core capture_field_count, LSP single-visit parity, and deletion freshness [closed]"]
    n12["dev-q.3.1.6.2: Ratchet sase-core, fix sase TUI/proc/doc gaps, and prove parity [closed]"]
    n13["dev-q.4: Epic 2 · integrate snipstop into bob-mac-capture (Swift and AppKit) [closed]"]
    n14["dev-q.4.1: Integrate Snipstop into Bob Mac Capture [closed]"]
    n15["dev-q.4.1.1: Pure-Swift CaptureCore Snipstop wire models, resolver, process client, ranker, and vendored golden vectors [closed]"]
    n16["dev-q.4.1.2: Pure-Swift CaptureSnippetSession, golden-vector replay, prose-safe guard, and moved CaptureSnippetResolver [closed]"]
    n17["dev-q.4.1.3: Background SnipstopCatalogStore, Settings section, AppKit Tab/Shift-Tab key chain, Undo, Escape retention, and 1/N footer capsule [closed]"]
    n18["dev-q.4.1.4: Ctrl-G S and Edit -&gt; Insert Snippet 5-row searchable auxiliary card [closed]"]
    n19["dev-q.4.1.5: Signposts, Capture docs updates, and precommit macos-26 CI verification [closed]"]
    n20["dev-q.5: Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover [closed]"]
    n21["dev-q.5.1: Upgrade Snipstop VS Code Export and Prepare Neovim LuaSnip Cutover [closed]"]
    n22["dev-q.5.1.1: Upgrade snipstop VS Code exporter and atomic --output [closed]"]
    n23["dev-q.5.1.2: Prepare scratch chezmoi LuaSnip cutover and 5-shim cleanup patch [closed]"]
    n24["dev-q.5.1.3: Run headless Neovim + sase-macro-lsp proof and finalize patch [closed]"]
    n25["dev-q.6: Public links · publish synthetic public research edition and reciprocal links [closed]"]
    n26["dev-q.7: Go live 2 · upgrade SASE onto snipstop and retire ace.snippets [closed]"]
    n27["dev-q.8: Go live 3 · sign and install Bob Mac Capture with snipstop on Mac [closed]"]
    n28["dev-q.9: Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
    n4 --> n7
    n4 --> n8
    n4 --> n9
    n4 --> n10
    n10 --> n11
    n10 --> n12
    n0 --> n13
    n13 --> n14
    n14 --> n15
    n14 --> n16
    n14 --> n17
    n14 --> n18
    n14 --> n19
    n0 --> n20
    n20 --> n21
    n21 --> n22
    n21 --> n23
    n21 --> n24
    n0 --> n25
    n0 --> n26
    n0 --> n27
    n0 --> n28
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n13
    n1 -.-> n20
    n2 -.-> n26
    n2 -.-> n27
    n3 -.-> n25
    n3 -.-> n26
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n11 -.-> n12
    n13 -.-> n25
    n13 -.-> n27
    n15 -.-> n16
    n16 -.-> n17
    n17 -.-> n18
    n18 -.-> n19
    n20 -.-> n25
    n20 -.-> n28
    n22 -.-> n23
    n23 -.-> n24
    n25 -.-> n28
    n26 -.-> n28
    n27 -.-> n28
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.1.md) | [dev-q.1](dev-q.1.md) | 0 |
| [bbugyi200.athena.dev-q.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.2.md) | [dev-q.2](dev-q.2.md) | 0 |
| [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.md) | [dev-q.3](dev-q.3.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.1/README.md) | [dev-q.3.1.1](dev-q.3.1.1.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.2.md) | [dev-q.3.1.2](dev-q.3.1.2.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.3](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.3.md) | [dev-q.3.1.3](dev-q.3.1.3.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.4/README.md) | [dev-q.3.1.4](dev-q.3.1.4.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.5.md) | [dev-q.3.1.5](dev-q.3.1.5.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.6.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.1.md) | [dev-q.3.1.6.1](dev-q.3.1.6.1.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.6.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3.1.6.2/README.md) | [dev-q.3.1.6.2](dev-q.3.1.6.2.md) | 0 |
| [bbugyi200.athena.dev-q.3.1.6.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md) | [dev-q.3.1.6](dev-q.3.1.6.md) | 1 |
| [bbugyi200.athena.dev-q.3.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.land.md) | [dev-q.3.1](dev-q.3.1.md) | 0 |
| [bbugyi200.athena.dev-q.4](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.md) | [dev-q.4](dev-q.4.md) | 0 |
| [bbugyi200.athena.dev-q.4.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.1/README.md) | [dev-q.4.1.1](dev-q.4.1.1.md) | 0 |
| [bbugyi200.athena.dev-q.4.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.2/README.md) | [dev-q.4.1.2](dev-q.4.1.2.md) | 0 |
| [bbugyi200.athena.dev-q.4.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.3/README.md) | [dev-q.4.1.3](dev-q.4.1.3.md) | 0 |
| [bbugyi200.athena.dev-q.4.1.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4.1.4/README.md) | [dev-q.4.1.4](dev-q.4.1.4.md) | 0 |
| [bbugyi200.athena.dev-q.4.1.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.5.md) | [dev-q.4.1.5](dev-q.4.1.5.md) | 0 |
| [bbugyi200.athena.dev-q.4.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.land.md) | [dev-q.4.1](dev-q.4.1.md) | 1 |
| [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.md) | [dev-q.5](dev-q.5.md) | 0 |
| [bbugyi200.athena.dev-q.5.1.1](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.1/README.md) | [dev-q.5.1.1](dev-q.5.1.1.md) | 0 |
| [bbugyi200.athena.dev-q.5.1.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.2/README.md) | [dev-q.5.1.2](dev-q.5.1.2.md) | 0 |
| [bbugyi200.athena.dev-q.5.1.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.3/README.md) | [dev-q.5.1.3](dev-q.5.1.3.md) | 0 |
| [bbugyi200.athena.dev-q.5.1.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md) | [dev-q.5.1](dev-q.5.1.md) | 1 |
| [bbugyi200.athena.dev-q.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.6/README.md) | [dev-q.6](dev-q.6.md) | 1 |
| [bbugyi200.athena.dev-q.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.7.md) | [dev-q.7](dev-q.7.md) | 0 |
| [bbugyi200.athena.dev-q.8](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.8.md) | [dev-q.8](dev-q.8.md) | 0 |
| [bbugyi200.athena.dev-q.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.9/README.md) | [dev-q.9](dev-q.9.md) | 1 |
| [bbugyi200.athena.dev-q.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.land/README.md) | [dev-q](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@9566715`](https://github.com/bbugyi200/dev--plans/commit/956671564eb371b86514a8aaf5bfc50129dc94f8) | chore(plans): mark neovim\_cutover plan done | [dev-q.5.1](dev-q.5.1.md) | 2026-12-18 13:27:06 EST |
| dev--plans | [`dev--plans@67f0a28`](https://github.com/bbugyi200/dev--plans/commit/67f0a28ecf301d67dd2a2c3101044f1fb7a3906c) | docs(plans): mark bob\_mac\_capture\_snipstop status done | [dev-q.4.1](dev-q.4.1.md) | 2026-12-18 19:50:09 EST |
| dev--plans | [`dev--plans@71c84d4`](https://github.com/bbugyi200/dev--plans/commit/71c84d40b2eca12e87529dc3ffd2a75697f80bf8) | docs(plans): complete snippet recovery and cutover plans | [dev-q.3.1.6](dev-q.3.1.6.md) | 2026-12-19 04:39:40 EST |
| dev | [`838d824`](https://github.com/bbugyi200/dev/commit/838d824abaf7f52cbbd9534881a859cfe5a73959) | docs(readme): add bbugyi200/snipstop to public repository research | [dev-q.6](dev-q.6.md) | 2026-12-19 04:43:57 EST |
| chezmoi | [`chezmoi@aa360db`](https://github.com/bbugyi200/dotfiles/commit/aa360db323c5d617f083ee09c11fa1bac9cae759) | feat(nvim): cut LuaSnip over to Snipstop VS Code export and retire SASE shims | [dev-q.9](dev-q.9.md) | 2026-12-19 07:39:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.4.1.land--2][1] | Confirm parent epic stays open | 1 |
| read-by | [agent:dev-q.5.1.1][2] | Need umbrella DECISIONS that child phases must honor | 1 |
| read-by | [agent:dev-q.5.1.land--code][3] | Check DISCOVERED ISSUE note and follow-up triage status | 2 |
| read-by | [agent:dev-q.6][4] | Need parent epic context and notes | 1 |
| read-by | [agent:dev-q.7--2][5] | Confirm parent epic remains open after closing phase 7 | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.4.1.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5.1.1/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.5.1.land.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.6/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.7.md

<!-- sase:referenced-by:end -->
