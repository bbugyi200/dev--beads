# Bead: dev-4s.1.3 — Make swarm members follow their bead (sase)

[Bead Pages](../README.md) / [dev-4s.1](dev-4s.1.md) / dev-4s.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-4s.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-4s.plan.md) · **Assignee:** `dev-4s.1.3` · **Size:** medium
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2026-12-31 08:59:22 EST
**Plan:** [202612/bead\_followers.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/bead_followers.md)

## Description

follow: record follows at launch, send people's changes to followers, and never fail a follower over a missed one. Adds the glossary strand.

## Notes

[2026-12-31T13:58:56Z · dev-4s.1.3] PROPOSED FOLLOW-UP: sase test_publication_without_target_warns_but_keeps_primary_successful fails in long checkout paths — in tests/test_commit_workflow_publication_outcomes.py the expected warning wraps mid-path. Reproduced on clean base 4ccfd8195f in a 101-character path; passes there in a short path. sase tool run labels it KNOWN.

[2026-12-31T13:59:00Z · dev-4s.1.3] PROPOSED FOLLOW-UP: [flake] sase tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut] — failed once in run ab1ef13bb79d6626db5b953832f3012c with "could not lock config file .git/config: File exists" while setting sase.workspaceGitObjectsSource; passed on two reruns of the unchanged tree.

[2026-12-31T13:59:05Z · dev-4s.1.3] PROPOSED FOLLOW-UP: sase just _setup fast-forwards sase-core past sase-core-revision.txt — when core master held a breaking change (db0d2c65 removed role_weights) before sase adopted it, sase tool run check gave 986 false failures (run 844a67b666a174213bd5095987b694c8). Consider building the pin, or warning when HEAD is past it.

[2026-12-31T13:59:10Z · dev-4s.1.3] PROPOSED FOLLOW-UP: check whether a former owner that relaunches as a follower is still counted as an owner — sase-core merges reader roles with "owner wins", so after a changed recipe bead_readers may keep the old role for that name. Seen by reading the code only; not reproduced.

[2026-12-31T13:59:22Z · dev-4s.1.3] Swarm members now follow their bead: follows is recorded at launch for every member but the owner, one resolver returns bead and role, only people's changes (bridge included) reach followers, and a follower never fails over a missed change, even under enforce. Glossary strand bead-follower added; no follow command and no agent notes, per DECISIONS. Verified on sase 4ccfd8195f with core db0d2c65: the last full sase tool run check (ab1ef13bb79d6626db5b953832f3012c) passed every lint and docs gate, with 28504 tests passed and 3 failed. Of those, the terminology allowlist was mine and is fixed (test passes); the reboot e2e was a git lock race that passed on rerun; the publication test also fails on the clean base in a long path. The full check was not repeated after the allowlist fix; ruff, format, mypy and the affected suites were, and pass. 203 bead-change tests, 19 e2e tests pass. The patch also applies to upstream dcfe340eaf, where the related suites pass.

## Dependencies

- **Depends on:** [dev-4s.1.1](dev-4s.1.1.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [dev-4s.1.2](dev-4s.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [dev-4s.1.4](dev-4s.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-4s.1.3](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.3/README.md) | [dev-4s.1.3](dev-4s.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-4f.1.land][1] | Independent sighting of the reboot e2e flake | 1 |
| read-by | [agent:dev-4s.1.3][2] | Check for changes before closing | 4 |
| read-by | [agent:dev-4s.1.4][3] | See what the previous phase landed | 3 |
| read-by | [agent:dev-4s.1.7][4] | Sibling state and notes for the contribute phase | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4f.1.land/README.md
[2]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.3/README.md
[3]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.4/README.md
[4]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-4s.1.7/README.md

<!-- sase:referenced-by:end -->
