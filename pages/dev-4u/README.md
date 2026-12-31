# Bead: dev-4u — bob-cli: record that the menu bar's capacity color is the free share

[Bead Pages](../README.md) / dev-4u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-4p--3](https://github.com/bugyi-life/dev--agents/blob/main/sessions/bbugyi200.apollo.dev-4p.md) · **Size:** small
**Created:** 2026-12-30 23:44:41 EST

## Description

Bob-cli's decision record explains the Mac menu bar's number by a gauge that no longer
exists. Bead `dev-4p` replaced the gauge with colored numbers on badges
(`gh:bobs-org/bob-mac-capture` commit 02962796). Bryan approved the design in
`plan:202612/menu_bar_capacity_colors.md`, but that plan could not approve a memory
change in another project. The proposal below comes from its step 5.

---

\## Memory update

- **Path:** `decisions/capacity-color-is-the-free-share.md (new) and decisions/capacity-glance-shows-room.md, in the bob-cli project`

**1. Add a record, `decisions/capacity-color-is-the-free-share.md`.**

- **Applies to.** Bob Mac Capture's menu bar item. The rows in its click menu keep the
  machine colors on their dots.
- **Claim.** In the menu bar, a count's color is the share of that machine that is free,
  in the ten steps SASE's TUI uses for `cap` and the usage windows (blue is almost all
  free, red almost none). Each count sits on a badge of its own. Color no longer says
  which machine it is: the place does, in the order of Bob's config, and hover or click
  names it. A full machine is `0` on solid red, an invalid count is `!` on solid red, and
  no answer is a gray `–`. A colored `0` means some room, but less than one agent.
- **The app picks the color** from the `used` and `limit` that bob sends, not from
  `fill`, which is rounded and gives the wrong step at some counts. Bob still sends every
  number and word.
- **Why.** Bryan asked for the TUI's gradient, on the counts instead of a bar below them,
  if they stay easy to read. Rejected:
  - Colored digits straight on the bar: contrast of only 1.6 to 3.0 on Bryan's blue bar.
  - Solid colored badges with dark digits: they color the background instead of the
    count, and a full machine no longer stands out.
  - One shared badge for all machines: slightly narrower, but the red "full" mark is
    cramped.
- **Cost.** The ten colors are a copy of SASE's palette, so a change there must be copied
  by hand. The fixture `Tests/Fixtures/capacity/sase-colors.json` is regenerated with
  `Scripts/generate-capacity-color-fixture.py`. The icon is about 13 points wider.
- **Reopens when** (proposed wording): SASE changes its palette or its steps, or Bryan
  can no longer tell the machines apart by place.
- **Evidence.** `plan:202612/menu_bar_capacity_colors.md`, bead `dev-4p`,
  bob-mac-capture 02962796, "Machine capacity" in its `docs/diagnostics.md`.

**2. Mark `decisions/capacity-glance-shows-room.md` as partly superseded** by the new
record, beside the existing note about `capacity-stays-out-of-the-footer`, with a link in
both directions. Only the gauge is replaced ("a sliver of color in the gauge already
hints at less than one"). Now a colored `0` gives that hint. Its four claims still hold.

## References

- [plan:202612/menu\_bar\_capacity\_colors.md](https://github.com/bugyi-life/dev--plans/blob/main/202612/menu_bar_capacity_colors.md)

## Lineage

```mermaid
flowchart TD
    n0["dev-4u: bob-cli: record that the menu bar's capacity color is the free share [open]"]
```
