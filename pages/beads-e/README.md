# Bead: beads-e — sase install-dev rewrites git/url/path plugins to bare PyPI requirements in dev mode

[Bead Pages](../README.md) / beads-e

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Created by:** [bbugyi200.athena.beads-2.land](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.beads-2.land.md) · **Size:** medium
**Created:** 2026-12-15 09:18:06 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:beads-2][1] | Proposed as a PROPOSED FOLLOW-UP by a beads-2 phase and triaged by its land agent |
| related | [bead:beads-h][2] | The Mac reinstall needs --with sase-bob because install-dev drops non-PyPI plugins without it (beads-e) |

[1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md
[2]: https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-h/README.md

<!-- sase:links:end -->

## Description

Proposed by beads-2.10 (PROPOSED FOLLOW-UP #1), triaged by the beads-2 land agent.

In dev mode, `tools/_sase_install_plan.py` `_resolve_dev_plugin` rewrites a
git/url/path plugin to a bare PyPI requirement whenever no durable sibling
`<sase>/../<name>` checkout exists. This applies both to a receipt entry and to
`--with "bob-sase @ git+…"`.

So a plugin that is not on PyPI (bob-sase is `Private :: Do Not Upload`) and was
installed via `sase plugin install <git-url>` or
`uv tool install sase --with "bob-sase @ git+…"` makes the next `acei`/install-dev fail
to resolve.

beads-2.10 verified this by calling `_resolve_dev_plugin` directly: a git receipt gave a
desired bare `bob-sase`.

Fix: keep git/url/path sources for unpublished plugins, as PyPI mode already does for
editable ones ("stays editable · not on PyPI"), and let `--with` take an editable path.

Current workaround: chezmoi links `~/projects/github/sase-org/bob-sase` ->
`../bobs-org/bob-sase` (chezmoi 28fb931d), so the sibling rule finds the checkout.

---

\## Bug

- **Location:** `sase tools/_sase_install_plan.py _resolve_dev_plugin`

Receipt or --with entry 'bob-sase @ git+https://github.com/bobs-org/bob-sase' with no sibling checkout -> _resolve_dev_plugin returns bare 'bob-sase'; next acei fails to resolve

Any non-PyPI plugin installed by git/url/path is dropped or breaks the next acei

## Lineage

```mermaid
flowchart TD
    n0["beads-e: sase install-dev rewrites git/url/path plugins to bare PyPI requirements in dev mode [ready]"]
```
