# TRACKER

Working board for Claude Code and Codex sessions in this repo. Read it at session start; update it
when work starts, finishes or blocks. One line per item, linking out for detail. IDs are `T-NNN` and
never reused. Done means verified (see `CLAUDE.md`), not just written.

Upcoming posts are queued in the learnings journal, not here. This repo only receives exports.

## Board
None. Personal repo with no team board, so `/track-sync` does not apply.

## Now
- (none)

## Next
- T-010 Medium (2 Jan 2027). Nos. 001, 002, 025 and 028 are published on Medium, and Maimul picks the rest from the ten remaining drafts. No. 001 had gone live from an old test copy whose code blocks had lost their line breaks; the code was pasted back and the update published, and it now matches the post block for block. The test copies are deleted.

## Blocked
- (none)

## Done
- T-009 2027-01-01 Cross-post to Medium: all 14 live posts drafted, unpublished (Maimul: "draft them all in medium. later i choose and post"). A plain import of No. 006 lost two thirds of the text, so the journal's `tools/make-medium.py` (learnings T-073) builds a plain page per post at `blog/<post>/medium/`, noindex, with no canonical link or og:url, since Medium's importer follows them. What the importer does: it caches by address (re-import with `?v=N`); drops captions, short label lines, italic-only lines, linked inline code, and some paragraphs and whole code blocks; can merge two bold paragraphs into one; flattens code (the page needs one `<br>` per line, a tab becomes one space, … becomes ...); adds an empty code box after each code block and empty blocks after headings; turns "No." into "№"; and sets the canonical link to the `/medium/` address. Each draft was compared block by block with its post, repaired in Medium's editor, checked in the reader view (code exact, all images, footer link to the post, no empty blocks), and given its SEO title, description, five topics and the post's own canonical link. sync: —
- T-008 2026-12-29 Nos. 001–006, 021, 023 and 024 corrected and re-posted after the proofread sweep (learnings T-063), one commit each (a00c44c … 2dcc3fc); Pages built, every post, cover, blog, feed and landing 200. sync: —
- T-007 2026-12-29 No. 022 corrected and re-posted (~80% tile, Puppeteer cause, memory caps, review fixes); Pages built, post, blog, feed and landing 200. sync: —
- T-006 2026-12-26 Site and blog back up. Likely cause: the repo was briefly made private (settings changed 2026-12-25 17:22 UTC), which on a free plan unpublishes Pages; going public again does not republish. A rebuild via `POST pages/builds` republished `b8afab9`. All 29 files return 200 live. sync: —
