# TRACKER

Working board for Claude Code and Codex sessions in this repo. Read it at session start; update it
when work starts, finishes or blocks. One line per item, linking out for detail. IDs are `T-NNN` and
never reused. Done means verified (see `CLAUDE.md`), not just written.

Upcoming posts are queued in the learnings journal, not here. This repo only receives exports.

## Board
None. Personal repo with no team board, so `/track-sync` does not apply.

## Now
- T-009 Cross-post to Medium (Maimul, 1 Jan 2027). The plain import of No. 006 kept the canonical link and the date but lost two thirds of the text and showed 13 copies of the cover. The journal's `tools/make-medium.py` (learnings T-073) builds a plain page per post at `blog/<post>/medium/`. 006's first version came back from the importer as the same broken copy: Medium follows the page's canonical link or og:url, so the page now has neither and the canonical link is set by hand in Medium. Next: import, check, fill the SEO settings; then No. 001 (Maimul wants a homelab post first). Nothing published on Medium.

## Next
- (none)

## Blocked
- (none)

## Done
- T-008 2026-12-29 Nos. 001–006, 021, 023 and 024 corrected and re-posted after the proofread sweep (learnings T-063), one commit each (a00c44c … 2dcc3fc); Pages built, every post, cover, blog, feed and landing 200. sync: —
- T-007 2026-12-29 No. 022 corrected and re-posted (~80% tile, Puppeteer cause, memory caps, review fixes); Pages built, post, blog, feed and landing 200. sync: —
- T-006 2026-12-26 Site and blog back up. Likely cause: the repo was briefly made private (settings changed 2026-12-25 17:22 UTC), which on a free plan unpublishes Pages; going public again does not republish. A rebuild via `POST pages/builds` republished `b8afab9`. All 29 files return 200 live. sync: —
