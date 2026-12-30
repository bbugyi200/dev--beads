# Bead: dev-43.1 — Build the four feature beads that dev-42 recommended

[Bead Pages](../README.md) / [dev-43](README.md) / dev-43.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-43--review](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-43.md) · **Assignee:** `dev-43.1.land`
**Created:** 2026-12-29 18:49:51 EST · **Closed:** 2026-12-30 04:29:33 EST
**Plan:** [202612/recommended\_feature\_beads.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/recommended_feature_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bbugyi200/dev--plans/blob/main/202612/recommended_feature_beads.md

<!-- sase:links:end -->

## Description

sase-bob sets up against SASE source without compiling Rust and passes its research tests, bob names the machine that owns each agent run, relating a task says when that starts an agent (in the terminal and in Obsidian), and the public research index and the Bob repositories' docs link to each other.

## Notes

[2026-12-30T09:29:33Z · dev-43.1.land] All six phases are done, and their commits are on the default branches: sase-bob ec46e89, 7fae0dc, 29ac169; bob-cli 9567cb60, db8562c6; bob-plugins 0c887da1, 39ce1265; dev--research cd39199; dev 1afc4e7.

Checked while landing:
- Setup: with no Rust toolchain on PATH, a fresh sase-bob clone installed the wheel for the pinned core 5307ec6b, from a path with a space. A second wheel with the same version replaced the first. 878 setup, research, client and logged run tests pass there.
- Owner: a debug bob built at db8562c6 names an owner on all 296 notes of the real vault (read only), and the logged run end-to-end tests pass with it (4 of 4).
- Starts: the bob-plugins notice tests, validate and docs:check pass. The vault has the same 2.153.0 build as the repository.
- Links: 68 links and fragments resolve, and the public study has no private details.
- CI: sase-bob went from 111 failing or erroring tests to 1. At 7fae0dc (run 52716431388) Python 3.13 has 4571 passes and only the dev-2l failure; GitHub canceled the 3.12 job, which had the same single failure on ec46e89. bob-cli CI is green on both commits. Its macOS unit job was already red before this epic (bob-cli-14e), and its run on db8562c6 was canceled before the unit tests finished.

Integration: nothing that landed since the epic began needed a change, including bob-cli 2cd48228.

Task beads: closed dev-2j, dev-15, dev-3p and dev-2q. dev-23, dev-y and dev-o stay open only for their rows in public_research_links.md, which the reviewer declined (update_links_note = no). dev-3i stays snoozed.

Follow-ups: no phase proposed any, and no new bead was needed. No epic symbols. The dev repository has no Justfile, so just check and just symvision do not apply.

With an older bob, sase-bob keeps probing for the owner and Obsidian's notice stays as it was. The bob installed on this host is still older (6a5b0d2).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-43.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.land/README.md) | [dev-43.1](dev-43.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| dev--plans | [`dev--plans@4eaca5c`](https://github.com/bbugyi200/dev--plans/commit/4eaca5ce26acfb47496e4aee7a57eabead794353) | chore(plans): mark the recommended feature beads plan done | [dev-43.1](dev-43.1.md) | 2026-12-30 04:30:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-43.1.5][1] | Check parent epic notes and decisions | 1 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-43.1.5/README.md

<!-- sase:referenced-by:end -->
