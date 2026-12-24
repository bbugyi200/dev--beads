# Bead: dev-20 — sase-core: plan validation skips a decision callout that opens a list item

[Bead Pages](../README.md) / dev-20

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.dev-1t.1.land](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.dev-1t.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 21:53:09 EST

## Description

Proposed by dev-1t.1.2 (#5) and reproduced by the dev-1t.1 land agent. Not caused by that epic.

`parse_decision_callouts` reads a decision header only on a line that starts with `>`, because `is_blockquote` strips nothing but spaces. A callout that opens a list item, `- > [!decision] id = key`, is skipped. Obsidian draws it as a callout, so the author sees a decision branch that SASE never checks: a misspelled ID or branch there raises no error.

dev-1t.1.2 counted 70 such callouts in 1,159 stored plans. Bob's plan reader draws and marks them like any other branch, so the reader and the validator now disagree.

Fix: strip list markers before the quote test, or report such a header as an error that says to move it to its own line. Check how the span's end is found for an indented quote.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/plan/decisions/callout.rs, is_blockquote and parse_callout_header`

Validate a tale plan with one decision, `receipt`, and this body:

\```markdown
- > [!decision] recipt
  > A successful import posts one line.
\```

`sase plan validate` passes, although no decision is called `recipt`. With the same header on its own line, without the `- `, validation fails with 1 error. Run on apollo on 2026-12-24.


An author can approve a plan whose decision branch matches no decision.

## Lineage

```mermaid
flowchart TD
    n0["dev-20: sase-core: plan validation skips a decision callout that opens a list item [open]"]
```
