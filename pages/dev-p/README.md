# Bead: dev-p — Ship bbugyi200/snipstop v0.1.0 shared snippet engine and CLI

[Bead Pages](../README.md) / dev-p

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.75.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.75.plan.md) · **Assignee:** `dev-p.land`
**Created:** 2026-12-18 08:23:59 EST
**Plan:** [202612/snipstop\_v0\_1\_0.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_v0_1_0.md)

## Description

Extract sase-core's pure-Rust snippet engine into the standalone public repository bbugyi200/snipstop (snipstop-core library + snipstop CLI) with scoped YAML 1.2 configuration, atomic keep-sorted editing, UTF-16 Capture JSON and VS Code exports, deterministic sase.yml migration, golden vectors, Diátaxis docs, CI, and release automation.

## Notes

[2026-12-18T14:10:10Z · research.79.cdx] DISCOVERED ISSUE: In bbugyi200/snipstop 945becc, an isolated Rust probe of session::plan_rich_snippet_expansion("$2 / $1", "", false, OffsetEncoding::Utf16) returned stops [(1,3), (2,0)] and exit 3. expand_rich stores only the two stops, so advance off #2 clears without returning to 3. session.rs uses stops.values().any instead of checking the last stop in numeric visit order. Please verify [1@3,2@0,0@3] and keep "$1" coalesced before the consumer contract freezes. fixtures/golden_vectors.json at that SHA has 8 expansion and 3 catalog cases, with no session edit traces or ZWJ case requested by dev-p phase 2. Please include these so Swift can replay them. No separate task.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [dev-p.1](dev-p.1.md) | Bootstrap public snipstop repository and Rust workspace | ✓ closed | small | 2026-12-18 | 1 | 0 |
| [dev-p.2](dev-p.2.md) | Extract and extend snipstop-core engine and golden vectors | ✓ closed | medium | 2026-12-18 | 1 | 0 |
| [dev-p.3](dev-p.3.md) | Implement config, atomic editor, exporters, migration, and schema | ✓ closed | medium | 2026-12-18 | 1 | 0 |
| [dev-p.4](dev-p.4.md) | Build standalone snipstop CLI and acceptance tests | ✓ closed | medium | 2026-12-18 | 1 | 0 |
| [dev-p.5](dev-p.5.md) | Add Diátaxis docs, generated CLI reference, CI, and release automation | ✓ closed | medium | 2026-12-18 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["dev-p: Ship bbugyi200/snipstop v0.1.0 shared snippet engine and CLI [in_progress]"]
    n1["dev-p.1: Bootstrap public snipstop repository and Rust workspace [closed]"]
    n2["dev-p.2: Extract and extend snipstop-core engine and golden vectors [closed]"]
    n3["dev-p.3: Implement config, atomic editor, exporters, migration, and schema [closed]"]
    n4["dev-p.4: Build standalone snipstop CLI and acceptance tests [closed]"]
    n5["dev-p.5: Add Diátaxis docs, generated CLI reference, CI, and release automation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-p.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-p.1.md) | [dev-p.1](dev-p.1.md) | 0 |
| [bbugyi200.athena.dev-p.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.2/README.md) | [dev-p.2](dev-p.2.md) | 0 |
| [bbugyi200.athena.dev-p.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.3/README.md) | [dev-p.3](dev-p.3.md) | 0 |
| [bbugyi200.athena.dev-p.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.4/README.md) | [dev-p.4](dev-p.4.md) | 0 |
| [bbugyi200.athena.dev-p.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.5/README.md) | [dev-p.5](dev-p.5.md) | 0 |
| [bbugyi200.athena.dev-p.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.land/README.md) | [dev-p](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-p.4][1] | Need parent epic design file and phase details for cli-binary | 1 |
| read-by | [agent:research.79.cdx][2] | Map completed snipstop work and migration boundaries | 1 |
| read-by | [agent:research.79.final][3] | Recheck live dev-p phase completion status before finalizing synthesis | 2 |
| read-by | [agent:research.79.gem][4] | Read dev-p epic bead for snipstop migration context | 1 |
| read-by | [agent:research.79.grk][5] | Need the snipstop migration epic context | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.cdx/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.final/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.gem/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.grk/README.md

<!-- sase:referenced-by:end -->
