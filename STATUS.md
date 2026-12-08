# 0121 Chaos Club — Official Website: Status

**Last updated:** 2026-12-08 ~21:05 UTC
**Location:** `~/workspace/chaos-club-website/` (11 files, 64 KB total)

## Status: IMPLEMENTED AND TESTED (locally). NOT LIVE — not yet published.

The site is complete and verified on a local server. It is **not** on the public
internet until the publish steps in README.md are done (GitHub repo creation is a
manual step — nova `gh` cannot create repos).

## Purpose

Fix the single reason TikTok rejected the developer app "Im Just Brum Studio"
(created 19 Aug 2026, rejected 25 Aug 2026): its Website URL was not a fully
developed official website. Reviewer note: *"Website must be fully developed.
A valid official website that houses information about your web and services."*
This site is that website.

## Test results (verified 2026-12-08, local server `python3 -m http.server`)

| Check | Result |
|---|---|
| All 7 pages serve HTTP 200 | PASS — index, about, episodes, platform, contact, privacy, terms |
| Assets serve HTTP 200 | PASS — `assets/style.css` (4,654 B), `assets/favicon.svg` (287 B) |
| HTML structure (Python `html.parser`, matching tags) | PASS — no errors on any page |
| Internal links resolve | PASS — zero broken local links on all pages |
| Mobile viewport meta + title on every page | PASS — all 7 pages |
| Content audit (scoped to this site) | PASS — no "lorem ipsum", no TikTok-approval/partnership claims, no testimonials (grep exit 1 = none found) |
| External URLs | Only one: `https://www.tiktok.com/@0121chaosclub` |
| No JavaScript, no external requests | PASS — text/CSS/SVG only |

## Facts used (all verified, none invented)

- Brand, tagline, bio, characters and episode titles/views from the verified
  TikTok profile (@0121chaosclub, 1,064 followers, 6,406 likes, 8 Dec 2026).
- 0121 = Birmingham dialling code.
- No personal data published (no phone, no home address, no email).
- Contact form intentionally disabled with an honest "opening soon" note.
- Platform page states plainly: TikTok integration is **pending approval, not live**;
  no TikTok approval or partnership is claimed anywhere.

## Remaining steps (exact)

1. Create public GitHub repo `0121-chaos-club` under `aroa73673-cmd` (browser, user signed in).
2. Push this directory's contents to `main` (root, including `.nojekyll`).
3. Repo Settings → Pages → Deploy from branch → `main` / `/ (root)` → Save.
4. Confirm `https://aroa73673-cmd.github.io/0121-chaos-club/` loads all pages.
5. Use that URL as the Website URL in the TikTok developer app (return
   "Im Just Brum Studio" to Draft, update URL, resubmit — or create a fresh
   0121 Chaos Club app with this URL from the start).

## What was NOT done

- Nothing submitted to TikTok; the "Im Just Brum Studio" app untouched.
- No repo or account created; no money spent.
