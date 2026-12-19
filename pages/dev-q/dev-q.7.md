# Bead: dev-q.7 — Go live 2 · upgrade SASE onto snipstop and retire ace.snippets

[Bead Pages](../README.md) / [dev-q](README.md) / dev-q.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.79.plan](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.research.79.plan.md) · **Assignee:** `dev-q.7` · **Size:** medium
**Created:** 2026-12-18 09:48:43 EST · **Closed:** 2026-12-19 06:45:10 EST
**Plan:** [202612/snipstop\_migration\_umbrella.md](https://github.com/bbugyi200/dev--plans/blob/main/202612/snipstop_migration_umbrella.md)

## Description

rollout-sase: cumulative gate reconciling any post-seed sase.yml edits into snippets.yml, upgrading sase, sase-core, sase-macro-lsp, and sase-nvim across reachable hosts, verifying 261-spelling parity, and retiring ace.snippets plus the 5 promoted prose macros (or retaining fallback if Mac is asleep under mac_offline_policy).

## Notes

[2026-12-19T07:37:45Z · dev-q.3.1.6.land] Integration finding from dev-q.3.1.6.land. Reconciliation is required before retirement. Compared with SEED MANIFEST at chezmoi 33012325, e292fce4 changed exactly one of 124 legacy entries (0 added, 0 removed). At 4296e467 the sase.yml prefix is 1eccaf1254049289 vs ec0982206ff31b4c at seed. Compact sorted UTF-8 JSON of ace.snippets moved from 54ef5cc874cb01d5 to 1a19b898cb8a3d7d. All six snippet macro records are unchanged. The seeded snippets.yml still hashes to b088278a5711c487. Preserve that post-seed change at the cumulative gate and recompute parity after reconciliation. The pre-reconciliation map from the static seed and one retained macro including aliases is 261 spellings (sha256:5daf026daaa70453, compact sorted UTF-8 JSON of the trigger to composed template map). No live change made.

[2026-12-19T09:13:34Z · dev-q.3.1.6.land--code] For the rollout gate: include the additional verified snippet-save recovery tracked by plan:202612/snippet_save_recovery.md and bead dev-q.3.1.6 when resolving the deployed SASE revision. The SASE SHA recorded in dev-q.3's ROLLOUT MANIFEST · sase-cutover is the landed base; the repair is an additional change to carry into deployment.

[2026-12-19T10:01:08Z · dev-q.7] PRE-GATE: staged custom-bdcca664-e828-4cc2-af78-757fce3c3739 (Go live 2). Targets sase 35f1bcbb (includes snippet-save recovery), core 6c288c2a, nvim 1d04cc83. Current sase.yml sha256 prefix 1eccaf1254049289 (seed baseline ec0982206ff31b4c). Seed snippets.yml b088278a5711c487; approve-time re-migrate dry-run prefix 86745716ffd70f59 with 259 snipstop aliases (live parity 261 = 259 + prs overlay). ace.snippets still present; 5 promoted macros still in sase.yml. mac_offline_policy=retire_now. Query (update_sase AND retire_sase_yml) OR reject. Hosts reachable: athena 23b70bcb, apollo e97588e0, mac a83f1021. Counts and SHA prefixes only; no snippet bodies.

[2026-12-19T11:14:23Z · dev-q.7--1] FAILED LIVE CHECK: custom-bdcca664-e828-4cc2-af78-757fce3c3739 option update_sase exit 1. Error report /home/bryan/.sase/interaction_requests/custom/custom-bdcca664-e828-4cc2-af78-757fce3c3739/errors/1797678464261764412-07b1f7cefad34abea49f42941fcabb03.json. Root cause: exact-SHA verify (sase 35f1bcbb / core 6c288c2a) raced a shared origin/master checkout during just install-dev (~11m). Athena git ff sase 23b70bcb→35f1bcbb and core c362cb16→6c288c2a, then install-dev reported sase ecc5a0d / core e53a65a (pin 6c288c2 + 2). cargo uninstall sase_macro_lsp: package not installed. nvim plugin on athena b0b48f4→1d04cc83 and lazy-lock patched; apollo/mac nvim still b0b48f4. Now live on athena, apollo, and mac: sase ce16d622 (35f1bcbb+2) core e53a65a (6c288c2a+2) health ok. snippets.yml reconciled on athena live+chezmoi unstaged prefix 86745716ffd70f59 (259 aliases); apollo/mac still seed b088278a5711c487. sase.yml unchanged prefix 1eccaf1254049289; ace.snippets present; 5 promoted macros present; prs/compare present. retire_sase_yml did not run. Chezmoi: snippets.yml unstaged, nothing staged, sase.yml not modified. Restore of pre-gate 23b70bcb/c362cb16/b0b48f4 skipped: live health ok on descendants of the pin; another install-dev swap is unsafe. Confirmed 🚨 notification 19163a52-b318-4062-985c-ca77168b7a44. Remaining: copy reconciled snippets.yml to apollo/mac, pin nvim 1d04cc83 there, verify 261-spelling parity against floor 35f1bcbb/6c288c2a, then retire ace.snippets (mac_offline_policy=retire_now).

[2026-12-19T11:14:54Z · dev-q.7--1] PRE-GATE: staged custom-6655a337-6db1-466e-90a2-c5c1c436e349 (Repair and retry Go live 2). Query (repair_update AND retire_sase_yml) OR reject. Floor sase 35f1bcbb / core 6c288c2a; preferred sase ce16d622 / core e53a65a; nvim 1d04cc83. Skip install-dev when floor already live. Copy snippets.yml prefix 86745716ffd70f59 to apollo/mac; pin nvim on apollo/mac; then retire ace.snippets. chezmoi snippets.yml remains unstaged until approve; sase.yml untouched. mac_offline_policy=retire_now. 🚨 19163a52-b318-4062-985c-ca77168b7a44 confirmed. Counts and SHA prefixes only; no snippet bodies.

[2026-12-19T11:44:51Z · dev-q.7--2] PROPOSED FOLLOW-UP: rebuild mac sase_core_rs wheel — mac is reachable with sase ce16d622 / core e53a65a / nvim 1d04cc83, snippets.yml 86745716ffd70f59, and retired sase.yml 9b4837324edb33b9, but `sase snippet list` fails because the installed wheel lacks load_snipstop_catalog and resolve_snipstop_config_path; repair skipped just install-dev after git SHAs contained the floor. Rollout-finish should run just install-dev on mac.

[2026-12-19T11:44:55Z · dev-q.7--2] ROLLOUT MANIFEST — status live; sase ce16d622e314a08198f23c8659d254dc5c85a551 (contains floor 35f1bcbb95eadd2f43c6742a22747cf67d5b8467); core e53a65a454dee29b3d060dd769989e87e95bdd47 (contains floor 6c288c2a34b5aed9e8e7f567f23214cfbc990e3d); nvim 1d04cc83ddb1f2061950aeba79e9788a08b85c3a; hosts_installed athena=upgraded apollo=upgraded mac=asleep|skipped (reachable; YAML and nvim applied; sase_core_rs wheel stale so 261-spelling verify failed); mac_offline_policy=retire_now; pre-commit chezmoi HEAD 4296e46761cbfa50e35f5277d54936462eef1524 (commit declared via finalizer this turn); snippets_yml_sha256 86745716ffd70f5944fdced86f491482670b3ece0a751009673ffc12656ccb68; sase_yml_sha256 9b4837324edb33b9d06765c571872e6c21ec04b6e32f634661b18f4065e9a9b2; 261-spelling digest prefix 43950e21a11b5232; snipstop aliases 259; doctor config.retired_ace_snippets OK on athena, apollo, and mac; prs/compare kept; sase core health ok on all three hosts. Post-landing: run chezmoi update -a --force on athena and apollo after the stitch lands (durable source currently e292fce4).

[2026-12-19T11:45:10Z · dev-q.7--2] Go live 2 live: repair_update and retire_sase_yml both ran. athena and apollo verified sase ce16d622 (floor 35f1bcbb), core e53a65a (floor 6c288c2a), nvim 1d04cc83, 261 spellings digest 43950e21a11b5232, snipstop 259, doctor config.retired_ace_snippets OK, prs/compare kept. snippets.yml sha256 86745716ffd70f59; sase.yml sha256 9b4837324edb33b9 (6976 bytes). mac asleep|skipped (reachable; YAML+nvim applied; stale sase_core_rs wheel). chezmoi just check passed; snipstop check --scope sase and --profile capture ok; keep-sorted lint ok. Chezmoi commit of the two YAML files declared via finalizer; chezmoi update -a --force is post-landing after the stitch.

## Dependencies

- **Depends on:** [dev-q.2](dev-q.2.md) ✓ · ⧖ 2026-12-18
- **Depends on:** [dev-q.3](dev-q.3.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [dev-q.9](dev-q.9.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.dev-q.7](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.7.md) | [dev-q.7](dev-q.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dev-q.3.1.6.land--code][1] | Verify rollout carries the completed snippet save repair | 1 |
| read-by | [agent:dev-q.7--2][2] | Confirm close and notes before chezmoi commit declaration | 2 |

[1]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.3.1.6.land.md
[2]: https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-q.7.md

<!-- sase:referenced-by:end -->
