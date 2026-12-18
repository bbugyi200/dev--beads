# Bead: dev-p — Ship bbugyi200/snipstop v0.1.0 shared snippet engine and CLI

[Bead Pages](../README.md) / dev-p

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.75.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.75.plan.md) · **Assignee:** `dev-p.land`
**Created:** 2026-12-18 08:23:59 EST · **Closed:** 2026-12-18 10:26:35 EST
**Plan:** [202612/snipstop\_v0\_1\_0.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_v0_1_0.md)

## Description

Extract sase-core's pure-Rust snippet engine into the standalone public repository bbugyi200/snipstop (snipstop-core library + snipstop CLI) with scoped YAML 1.2 configuration, atomic keep-sorted editing, UTF-16 Capture JSON and VS Code exports, deterministic sase.yml migration, golden vectors, Diátaxis docs, CI, and release automation.

## Notes

[2026-12-18T14:10:10Z · research.79.cdx] DISCOVERED ISSUE: In bbugyi200/snipstop 945becc, an isolated Rust probe of session::plan_rich_snippet_expansion("$2 / $1", "", false, OffsetEncoding::Utf16) returned stops [(1,3), (2,0)] and exit 3. expand_rich stores only the two stops, so advance off #2 clears without returning to 3. session.rs uses stops.values().any instead of checking the last stop in numeric visit order. Please verify [1@3,2@0,0@3] and keep "$1" coalesced before the consumer contract freezes. fixtures/golden_vectors.json at that SHA has 8 expansion and 3 catalog cases, with no session edit traces or ZWJ case requested by dev-p phase 2. Please include these so Swift can replay them. No separate task.

[2026-12-18T15:10:02Z · dev-p.land] Land audit (steps 1-3) for dev-p: verified all 5 phases (dev-p.1..dev-p.5) closed with commits e1232dd, 945becc, 2818e27, 94adc62, 9ce040a on bbugyi200/snipstop main, dev-p.1 initial NO COMMIT (blocked) resolved by dev-p.1--1, all 5 reviewer DECISIONS honored, just check and cargo +1.89 check pass, and zero --epic-symbol entries exist. Step 2 integration: zero outside commits landed in dev or snipstop since dev-p started (public research links are scoped to Follow-up Epic 4). Step 3 follow-up triage: 0 PROPOSED FOLLOW-UP notes across dev-p.1..dev-p.5; optional human post-epic ops (sase init -p gh_bbugyi200__snipstop, crates.io trusted publishing setup, HOMEBREW_TAP_TOKEN secret) remain documented human ops, no task bead filed. Remaining epic defects uncovered and planned in a remediation tale before closing dev-p: (1) dev-p Note #1 DISCOVERED ISSUE from research.79.cdx: session.rs uses stops.values().any instead of next_back() breaking out-of-order ' / ' exit stop, and fixtures/golden_vectors.json lacks ZWJ, out-of-order, and session edit trace vectors; (2) CLI expand loses alias capitalization (e.g. 'snipstop expand Fe') and doctor fails to propagate diagnostics errors into ok/exit code; (3) broken root-relative links in README.md + docs-check gap, inaccurate wire-contract.md/scopes-and-profiles.md/quickstart.md claims; (4) release.yml missing outputs on release-plz-release, empty CARGO_REGISTRY_TOKEN breaking OIDC, unpinned release-plz/action, release-binaries.yml missing ref/locked/completions/native binary smoke test and no-op homebrew stub, and release-plz.toml release_commits missing breaking non-feat commits.

[2026-12-18T15:26:35Z · dev-p.land] dev-p.1..dev-p.5 verified closed; landed session coalescing fix (next_back), golden vectors + session_traces (ZWJ/out-of-order), CLI expand alias caps + doctor exit 1, docs/docs-check fixes, release workflows + release-plz.toml; just check and cargo +1.89 check/test pass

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
    n0["dev-p: Ship bbugyi200/snipstop v0.1.0 shared snippet engine and CLI [closed]"]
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

## Dependencies

- **Blocks:** [dev-q.1](../dev-q/dev-q.1.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-p.1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-p.1.md) | [dev-p.1](dev-p.1.md) | 0 |
| [bbugyi200.athena.dev-p.2](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.2/README.md) | [dev-p.2](dev-p.2.md) | 0 |
| [bbugyi200.athena.dev-p.3](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.3/README.md) | [dev-p.3](dev-p.3.md) | 0 |
| [bbugyi200.athena.dev-p.4](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.4/README.md) | [dev-p.4](dev-p.4.md) | 0 |
| [bbugyi200.athena.dev-p.5](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.5/README.md) | [dev-p.5](dev-p.5.md) | 0 |
| [bbugyi200.athena.dev-p.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-p.land.md) | [dev-p](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@c33ded0`](https://github.com/bbugyi200/dev--plans/commit/c33ded013d81ff8cdd0774b942843b6f2b83505e) | chore(plans): mark snipstop v0.1.0 epic plan done | [dev-p](README.md) | 2026-12-18 10:28:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-p.4][1] | Need parent epic design file and phase details for cli-binary | 1 |
| read-by | [agent:dev-p.5][2] | Need epic scope for phase work | 1 |
| read-by | [agent:research.79.cdx][3] | Map completed snipstop work and migration boundaries | 1 |
| read-by | [agent:research.79.final][4] | Recheck live dev-p phase completion status before finalizing synthesis | 2 |
| read-by | [agent:research.79.gem][5] | Read dev-p epic bead for snipstop migration context | 1 |
| read-by | [agent:research.79.grk][6] | Need the snipstop migration epic context | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.4/README.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-p.5/README.md
[3]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.cdx/README.md
[4]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.final/README.md
[5]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.gem/README.md
[6]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.research.79.grk/README.md

<!-- sase:referenced-by:end -->
