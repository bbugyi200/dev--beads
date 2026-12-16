# Bead: dev-o — Link sase-bob public design research into the index and docs

[Bead Pages](../README.md) / dev-o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.jb.f1.f0--code](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.apollo.jb.f1.f0.md) · **Size:** medium
**Created:** 2026-12-16 10:10:30 EST

## Description

The 2026-12 public-research-links tale (`plan:202612/public_research_link_memory.md`) added `sase/memory/public_research_links.md` and surveyed canonical public reports against the index. One report qualifies under that note's "What qualifies" test and is not listed.

Root cause: `202612/bob_sase_agent_loop/bob_sase_agent_loop.md` is the design study behind `bobs-org/sase-bob` (decisions, rejected alternatives, and the current loop shape) and was never added to `202612/public_repositories.md` or the sase-bob docs.

\## Qualifying report

| Report | Public repository | Likely doc page | Sanitization |
| --- | --- | --- | --- |
| `research:202612/bob_sase_agent_loop/bob_sase_agent_loop.md` | `bobs-org/sase-bob` | README **Ownership rules** / **The `#bob` macro**; contextual links in `docs/macro.md` and `docs/dispatch.md` | The file has no `Public research edition` header. It names hostnames (`athena`, `apollo`), live vault counts, writer-host inventory, and UI screenshots. Public edition must use synthetic examples and omit hostnames, machine inventory, logs, personal accounts, and private screenshots. |

Surveyed and did not qualify (point-in-time status, reading guide, or Bryan's own setup): `202612/beads1_watcher_failure_alerts.md`, `202612/claude_weekly_reset_expiry.md`, `202612/dev2_successor_epics/dev2_successor_epics.md`, `202612/release_trains_merge_queues_reading_guide/release_trains_merge_queues_reading_guide.md`, `202612/sase_bob_agent_tag_autodispatch.md`.

\## What to do

Follow `sase/memory/public_research_links.md`. Open `research` and `gh:bobs-org/sase-bob` with `/sase_repo`. In the same turn:

1. Publish a public edition of the report (header `[sase-bob](implementing file) · YYYY-MM · Public research edition`, related studies, `[All topics]` footer) after sanitizing.
2. Add a `## [bobs-org/sase-bob](url)` heading and table row to `202612/public_repositories.md`.
3. Add the README index route and contextual doc links in sase-bob.
4. Add a **sase-bob** bullet to the dev README "Public repository research" section.
5. Add a Repositories table row to `sase/memory/public_research_links.md` (`sase repo open gh:bobs-org/sase-bob`, branch `main`, README + `docs/*.md`) and republish with `sase memory init`.

Make no other memory-note edits. Default branch for sase-bob is `main`.

---

\## Feature proposal

Link the unindexed public design study `research:202612/bob_sase_agent_loop/bob_sase_agent_loop.md` to `bobs-org/sase-bob`: sanitize it into a public edition, add the index heading, README/docs routes, a dev README bullet, and a Repositories table row on `sase/memory/public_research_links.md`.


The approved public-research-links tale only adds the +dev memory note and a survey. It forbids editing the research sidecar, sase-bob, or other public-repo docs in that turn.

## References

- [research:202612/bob\_sase\_agent\_loop/bob\_sase\_agent\_loop.md](https://github.com/bbugyi200/dev--research/blob/HEAD/202612/bob_sase_agent_loop/bob_sase_agent_loop.md)
- [plan:202612/public\_research\_link\_memory.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/public_research_link_memory.md)

## Lineage

```mermaid
flowchart TD
    n0["dev-o: Link sase-bob public design research into the index and docs [open]"]
```
