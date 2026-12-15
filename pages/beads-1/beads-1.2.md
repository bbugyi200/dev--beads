# Bead: beads-1.2 — Rebuild dev--agents without the podcast runs and the 1mq session

[Bead Pages](../README.md) / [beads-1](README.md) / beads-1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Created by:** [bbugyi200.athena.1mq--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.1mq.md) · **Assignee:** `beads-1.2` · **Size:** large
**Created:** 2026-12-14 21:29:06 EST · **Closed:** 2026-12-15 15:14:00 EST
**Plan:** [202612/make\_dev\_repos\_public.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/make_dev_repos_public.md)

## Description

agents_purge: freeze publication and archive the local publication sources for research.60, research.61, and agent session 1mq out of SASE's view. Remove those runs and every unproven captured object from dev--agents history. Keep the original as private dev--agents-prepurge, push a self-consistent rebuilt history, then replace the agents clones on athena and apollo.

## Notes

[2026-12-15T19:14:34Z · beads-1.2] agents_purge progress (coder member, no outward change yet): preconditions passed (no purge target live on athena or apollo; research.60.cdx--gate is the known dead gate). Archived the local sources of all 22 target runs (research.60 x9, research.61 x8, 1mq x5) on athena: 173 items (22 artifact dirs, 18 revival_inputs dirs, 45 chats, 72 dismissed bundles selected by artifacts_dir, 16 output-artifact dirs), counts exactly as planned, moved with mv into ~/sase-purge-archive/dev--agents/ (mode 700; MANIFEST.txt lists every move). Rebuilt the agent index (28521 -> 28499 rows, 0 stale) and the dismissed-bundle index (77173 -> 77101); no sase agent show/list/search resolves a target. index verify still reports the 2 corrupt rows that predate this phase; index gc was not needed (0 stale rows) and would have touched ~98k unrelated rows, so it was not run. 3 dismissed_agents identity rows (names + timestamps only, no content) remain for research.60.cdx--gate, 1mq--gate and 1mq--gate-0; they cannot publish without artifact dirs. Rescan of remaining dev-scoped local sources: 93 files hit, all the same generic word (instruction-bundle JSON key, a tool name, the test-warning sentence), judged not leaks. Tooling in ~/sase-purge-archive/staging/agents_purge/ (scan.py masking scanner, archive_sources.py, rebuild.sh + consistency.py, verify.sh, holder.py freeze, cutover.sh). Rebuild is deterministic (same origin SHA -> same T twice). Two full dry runs of cutover.sh passed on both machines (real freeze + restore, maintenance active while frozen, clones back clean, sync ready). Final reviewed rebuild: origin main 9db88a5 (56 commits) -> f810eb6 (57 = filtered + 1 consistency commit); 0 whole commits dropped (every target commit also touched shared pages); 127 history paths dropped; 0 files/objects paths ever existed; verify checks a-f all PASS; only the 2 allowlisted beads-2.3 blobs hit the show-name scan; 179 old blobs still name the purged runs (no show names). Staging the cutover gate next; beads-1.2 stays open for the gate follow-up.

[2026-12-15T20:13:29Z · tailnet-34.1] agents_purge post-gate (run by tailnet-34.1 for epic tailnet-34; the approve follow-up member was killed before any post-gate step). Cutover gate custom-ef65b21b-d0b8-4844-8e6b-e255cbdd4fb1 ran at 14:25 EST with status ok, stage done: base B=1a1d8100df96 (58 commits) rebuilt to tip T=9f609ef7fbe5 (59 = 58 filtered + 1 consistency commit); 0 commits dropped; 127 history paths deleted (drop-list sha256 72eb7b80a8a4); 0 files/objects paths ever existed, so 0 captured objects purged. Purged runs: research.60 (9), research.61 (8), 1mq (5); session 1mq was never published. Origin main is now 608fe6f80 (62 commits), a fast-forward descendant of T through 3 sync commits. Clones replaced: 1 on athena, 1 on apollo, none on the mac (no dev project there). Archives: local sources listed in ~/sase-purge-archive/dev--agents/MANIFEST.txt (athena); old clones at ~/sase-purge-archive/dev--agents/clones/athena-20261215T192538Z/agents (athena) and ~/sase-purge-archive/dev--agents/clones/apollo-20261215T192539Z/agents (apollo); the original history is the private repo bbugyi200/dev--agents-prepurge. Allowlisted non-leak blobs (the only show-scan hits): 2a7975f4f0a4 and bf6fb0ad09c2 (beads-2.3 chat.md and prompt_steps.json). 179 history blobs still name research.60/61 or 1mq (old snapshot, README and manifest versions and raw transcripts); the publish phase should expect them.

[2026-12-15T20:13:33Z · tailnet-34.1] agents_purge post-gate checks, re-run 2026-12-15 ~15:10 EST: step 6.8 on athena and apollo - each agents clone's origin/main descends from T, 0 drop-regex paths in git log --name-only, axe maintenance not active, no placeholder. sase agent sync -c -r -j -p dev: apollo ahead=0 behind=0; athena was behind=1 from a routine post-cutover publish, fast-forwarded with sase agent sync -p dev, then ahead=0 behind=0; no quarantine diagnostics on either. refs/sase/recovery/*: none in either clone (0 refs under refs/sase/). Fresh mirror of the new origin at 608fe6f80: scan.py blobs found blobs=1373 hit_blobs=2 (both allowlisted) unreviewed_blobs=0 commit_msg_hits=0 path_name_hits=0; history drop-path hits 0. bbugyi200/dev--agents and bbugyi200/dev--agents-prepurge are both PRIVATE. sase bead epic-symbols beads-1.2: none. Staging ~/sase-purge-archive/staging/agents_purge/ removed on athena and apollo, plus the /tmp mirror; scan.py, holder.py, common.sh and the 2-blob allowlist were first copied to ~/sase-dev1-finish/ for tailnet-34's later phases. ~/sase-purge-archive/dev--agents/ is kept.

[2026-12-15T20:13:41Z · tailnet-34.1] PROPOSED FOLLOW-UP: sase axe maintenance enter records the CLI's own PID, so the next axe tick clears the marker as stale - maintenance entered from a shell does not hold; the purge had to hold it from a live holder process (holder.py's start_maintenance from its own PID).

[2026-12-15T20:13:46Z · tailnet-34.1] PROPOSED FOLLOW-UP: the epic plan's Spotify command must be sase spotify podcasts list -j (names at .data.podcasts[].name, result must be ok and complete) - for beads-1.3's final scan.

[2026-12-15T20:13:50Z · tailnet-34.1] PROPOSED FOLLOW-UP: render_browsing_payload output is not byte-stable across SASE versions and install paths, so every re-render churns about 9 agents pages that did not otherwise change.

[2026-12-15T20:14:00Z · tailnet-34.1] Verified post-gate: cutover gate custom-ef65b21b status ok (B 1a1d8100df96 -> T 9f609ef7fbe5, 0 commits dropped, 127 paths deleted); both clones on the new history (origin/main descends from T, 0 drop paths), sync check clean on athena and apollo, no recovery refs, no placeholder, maintenance inactive; fresh-mirror blob scan: only the 2 allowlisted blobs hit; dev--agents and dev--agents-prepurge PRIVATE; no epic symbols; staging removed, ~/sase-purge-archive/dev--agents/ kept.

## Dependencies

- **Depends on:** [beads-1.1](beads-1.1.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [beads-1.3](beads-1.3.md) ◐ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.beads-1.2](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-1.2.md) | [beads-1.2](beads-1.2.md) | 0 |
