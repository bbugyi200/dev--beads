# Bead: dev-z — Migrate Bob tasks from #agent\_\* tags to task-owned sase blocks

[Bead Pages](../README.md) / dev-z

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7c.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.7c.plan.md) · **Assignee:** `dev-z.land`
**Created:** 2026-12-19 15:50:05 EST
**Plan:** [202612/sase\_macro\_code\_blocks.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/sase_macro_code_blocks.md)

## Description

Retire #agent_plan and #agent_research in favor of plain #agent plus a reusable Zone 3 sase code block with resident sase lsp parity across Obsidian and Bob Mac Capture, declarative task_dispatch compilation with {{ bead_id }} and +project overrides, and scoped Snipstop expansion.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-z.1](dev-z.1.md) | SASE core language, LSP context, static analyzer, and task\_dispatch compilation | ◐ in_progress | xlarge | 2026-12-19 | 0 | 0 |
| [dev-z.2](dev-z.2.md) | Bob CLI container fence scanner, Zone 3 SaseBlock anatomy, requests v2, write guard, capture rev 52, and glossary | ◐ in_progress | xlarge | 2026-12-19 | 0 | 0 |
| [dev-z.3](dev-z.3.md) | sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout | ◐ in_progress | large | 2026-12-19 | 0 | 0 |
| [dev-z.4](dev-z.4.md) | Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and chezmoi config | ◐ in_progress | xlarge | 2026-12-19 | 0 | 0 |
| [dev-z.5](dev-z.5.md) | Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop | ◐ in_progress | xlarge | 2026-12-19 | 0 | 0 |
| [dev-z.6](dev-z.6.md) | Dry-run vault migration and hard retirement of #agent\_plan and #agent\_research | ◐ in_progress | large | 2026-12-19 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["dev-z: Migrate Bob tasks from #agent_* tags to task-owned sase blocks [in_progress]"]
    n1["dev-z.1: SASE core language, LSP context, static analyzer, and task_dispatch compilation [in_progress]"]
    n2["dev-z.2: Bob CLI container fence scanner, Zone 3 SaseBlock anatomy, requests v2, write guard, capture rev 52, and glossary [in_progress]"]
    n3["dev-z.3: sase-bob reader, static +project/exposure checks, $(...) policy, and dual-read rollout [in_progress]"]
    n4["dev-z.4: Obsidian bob-sase LSP plugin, #agent capsule mark, bob-snippets sase scope, and chezmoi config [in_progress]"]
    n5["dev-z.5: Bob Mac Capture resident sase lsp, preload/diff UX, and sase-scope Snipstop [in_progress]"]
    n6["dev-z.6: Dry-run vault migration and hard retirement of #agent_plan and #agent_research [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```
