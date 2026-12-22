# Bead: dev-1s — macos-ci-check: a used-up GitHub API quota is reported as a lost login and ends the watch

[Bead Pages](../README.md) / dev-1s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.dev-1e.1.3.land--1](https://github.com/bbugyi200/dev--agents/blob/main/sessions/bbugyi200.athena.dev-1e.1.3.land.md) · **Size:** small
**Created:** 2026-12-22 15:59:34 EST

## Description

`macos-ci-check` treats every GitHub HTTP 403 as a lost login. GitHub also answers 403 when the hourly API quota is used up, so a long watch ends at once with exit 2 and "gh is not authenticated for this repository; run gh auth login". The login is fine and nobody needs to log in.

**Root cause.** `AUTH_MARKERS` contains `"http 403"`, and `classify_gh_error` tests those markers before anything else. `gh_json` then raises `Unrun` with no retry. The preflight has the same problem: `gh auth status` exits nonzero while the quota is used up and calls the token invalid.

**Seen on 2026-12-22.** `macos-ci-check --landed` for bob-mac-capture `e1c70167` stopped after 2h 25m of waiting. Both test shards had passed by then. The response headers said `X-Ratelimit-Remaining: 0`, `X-Ratelimit-Resource: core`, with a reset time minutes away.

**Suggested fix.** Recognise "rate limit exceeded" before the auth markers, in both the polling path and the preflight. Wait until the reset time, within the check's own deadline, and say so in the log. A 403 that is not a quota error should still count as auth. The script must stay byte-identical in bob-mac-capture (`Scripts/macos-ci-check`) and bob-cli (`scripts/dev/macos-ci-check`), and both offline test files need the new case.

---

\## Bug

- **Location:** `Scripts/macos-ci-check (bob-mac-capture) and scripts/dev/macos-ci-check (bob-cli): AUTH_MARKERS, classify_gh_error, and the gh auth status preflight`

Pass classify_gh_error a failed result whose stderr is 'HTTP 403: API rate limit exceeded for user ID 1.' It returns 'auth'; gh_json then raises Unrun and the check exits 2. Confirmed offline on bob-mac-capture e1c70167.

Long macOS CI watches stop early on athena, where agents share one 5000-per-hour quota, and the message sends the reader to fix a login that works.

## Lineage

```mermaid
flowchart TD
    n0["dev-1s: macos-ci-check: a used-up GitHub API quota is reported as a lost login and ends the watch [open]"]
```
