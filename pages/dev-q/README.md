# Bead: dev-q — Complete the Snipstop migration across SASE, Bob Mac Capture, and Neovim

[Bead Pages](../README.md) / dev-q

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.land`
**Created:** 2026-12-18 09:48:42 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

One shared ~/.config/snipstop/snippets.yml catalog powers SASE, Bob Mac Capture, and Neovim LuaSnip with zero snippet downtime; three parallel xlarge child epics land tested, inert code unattended and four cumulative rollout gates own every host install and live chezmoi cutover

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-q.1](dev-q.1.md) | Contract · wait for dev-p, harden snipstop-core, and freeze contract manifest | ◐ in_progress | medium | 2026-12-18 | 1 | 0 |
| [dev-q.2](dev-q.2.md) | Go live 1 · install snipstop and seed additive snippets.yml | ◐ in_progress | small | 2026-12-18 | 1 | 0 |
| [dev-q.3](dev-q.3.md) | Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core | ◐ in_progress | xlarge | 2026-12-18 | 1 | 0 |
| [dev-q.4](dev-q.4.md) | Epic 2 · integrate snipstop into bob-mac-capture (Swift and AppKit) | ◐ in_progress | xlarge | 2026-12-18 | 1 | 0 |
| [dev-q.5](dev-q.5.md) | Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover | ◐ in_progress | xlarge | 2026-12-18 | 1 | 0 |
| [dev-q.6](dev-q.6.md) | Public links · publish synthetic public research edition and reciprocal links | ◐ in_progress | medium | 2026-12-18 | 1 | 0 |
| [dev-q.7](dev-q.7.md) | Go live 2 · upgrade SASE onto snipstop and retire ace.snippets | ◐ in_progress | medium | 2026-12-18 | 1 | 0 |
| [dev-q.8](dev-q.8.md) | Go live 3 · sign and install Bob Mac Capture with snipstop on Mac | ◐ in_progress | small | 2026-12-18 | 1 | 0 |
| [dev-q.9](dev-q.9.md) | Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof | ◐ in_progress | medium | 2026-12-18 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["dev-q: Complete the Snipstop migration across SASE, Bob Mac Capture, and Neovim [in_progress]"]
    n1["dev-q.1: Contract · wait for dev-p, harden snipstop-core, and freeze contract manifest [in_progress]"]
    n2["dev-q.2: Go live 1 · install snipstop and seed additive snippets.yml [in_progress]"]
    n3["dev-q.3: Epic 1 · cut over sase-core, sase, and sase-nvim onto snipstop-core [in_progress]"]
    n4["dev-q.4: Epic 2 · integrate snipstop into bob-mac-capture (Swift and AppKit) [in_progress]"]
    n5["dev-q.5: Epic 3 · upgrade VS Code export and prepare Neovim LuaSnip cutover [in_progress]"]
    n6["dev-q.6: Public links · publish synthetic public research edition and reciprocal links [in_progress]"]
    n7["dev-q.7: Go live 2 · upgrade SASE onto snipstop and retire ace.snippets [in_progress]"]
    n8["dev-q.8: Go live 3 · sign and install Bob Mac Capture with snipstop on Mac [in_progress]"]
    n9["dev-q.9: Go live 4 · activate Neovim export, remove 5 shims, and run end-to-end proof [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n7
    n2 -.-> n8
    n3 -.-> n6
    n3 -.-> n7
    n4 -.-> n6
    n4 -.-> n8
    n5 -.-> n6
    n5 -.-> n9
    n6 -.-> n9
    n7 -.-> n9
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.1.md) | [dev-q.1](dev-q.1.md) | 0 |
| [bbugyi200.athena.dev-q.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.2/README.md) | [dev-q.2](dev-q.2.md) | 0 |
| [bbugyi200.athena.dev-q.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.3/README.md) | [dev-q.3](dev-q.3.md) | 0 |
| [bbugyi200.athena.dev-q.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.4/README.md) | [dev-q.4](dev-q.4.md) | 0 |
| [bbugyi200.athena.dev-q.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.5/README.md) | [dev-q.5](dev-q.5.md) | 0 |
| [bbugyi200.athena.dev-q.6](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.6/README.md) | [dev-q.6](dev-q.6.md) | 0 |
| [bbugyi200.athena.dev-q.7](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.7/README.md) | [dev-q.7](dev-q.7.md) | 0 |
| [bbugyi200.athena.dev-q.8](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.8/README.md) | [dev-q.8](dev-q.8.md) | 0 |
| [bbugyi200.athena.dev-q.9](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.9/README.md) | [dev-q.9](dev-q.9.md) | 0 |
| [bbugyi200.athena.dev-q.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-q.land/README.md) | [dev-q](README.md) | 0 |
