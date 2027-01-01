# Bead: dev-55.1.5 — Turn it on in chezmoi and write down the term

[Bead Pages](../README.md) / [dev-55.1](dev-55.1.md) / dev-55.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-55.plan](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.athena.dev-55.plan.md) · **Assignee:** `dev-55.1.5` · **Size:** small
**Created:** 2026-12-31 17:09:04 EST · **Closed:** 2027-01-01 01:57:23 EST
**Plan:** [202612/capacity\_pacing.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/capacity_pacing.md)

## Description

turn-on: enable pacing and exclude hypnos in the chezmoi Bob config, add the approved glossary and decision records to bob-cli, and check the live result.

## Notes

[2027-01-01T06:57:17Z · dev-55.1.5] PROPOSED FOLLOW-UP: `chezmoi update -a --force` is still owed on athena — the capacity_pacing config commit only lands after this phase turn ends, so the land agent should run it once that commit is on chezmoi master.

[2027-01-01T06:57:23Z · dev-55.1.5] Enabled agents.capacity_pacing and set capacity_pacing: false on hypnos in chezmoi home/dot_config/bob/config.yml; added the Capacity Pacing glossary entry and the capacity-pacing-picks-at-capture decision to bob-cli, marked capacity-glance-shows-room superseded in part (clause 3, %sase:auto only) and regenerated memory and docs pages. Verified: chezmoi keep-sorted lint and pass_git_sync bashunit (28 passed); bob-cli just docs-gen, just docs-check (449 passed, 1 skipped font test), sase tool run check (98a9f5dd266fcbf891278a998c288072, succeeded). Live on athena with a debug build of bob-cli 1e1e3ec8a, real gateways, throwaway vault and state: bob agents capacity ends 'auto → athena · 50% free' with hypnos 'not automatic' though idle; dry run of 'Pacing check %o:agent %sase:auto' picked athena with machine_pick (reason room); with the switch removed it refused with capacity_pacing_off naming agents.capacity_pacing. The dry runs used a config copy without the agent: signature block, since bob refuses agent requests from agents. No real vault write. STILL OWED: chezmoi update -a --force after the commit lands. hypnos (read over SSH, unchanged) has bob 0.11.0+g7211db5, which predates auto, and Bob Mac Capture 0.1.0+1100.g15ec191, which predates af4d54a7: Bryan needs to update both. athena's installed bob is 0.10.0+391.g896af0d, also without auto.

## Dependencies

- **Depends on:** [dev-55.1.4](dev-55.1.4.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-55.1.5](https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md) | [dev-55.1.5](dev-55.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0c1de3a`](https://github.com/bbugyi200/dotfiles/commit/0c1de3a111f41a8fccee8931a632e671ba71cb1a) | feat(bob): turn on capacity pacing and keep hypnos out of it | [dev-55.1.5](dev-55.1.5.md) | 2027-01-01 01:58:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-55.1.5][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bugyi-life/dev--agents/blob/main/agents/bbugyi200.athena.dev-55.1.5/README.md

<!-- sase:referenced-by:end -->
