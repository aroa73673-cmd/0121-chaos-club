# 0121 Chaos Club — Official Website

**Status: IMPLEMENTED AND TESTED (locally). NOT LIVE — not yet published to GitHub Pages.**

## Purpose

A real, complete, public website for the 0121 Chaos Club brand. It exists to satisfy
TikTok's developer-app review requirement: *"a valid official website that houses
information about your web and services."* The TikTok developer app
**"Im Just Brum Studio"** (created 19 Aug 2026) was rejected on 25 Aug 2026 for
exactly one reason — its Website URL was not a fully developed official website.
This site fixes that.

## Pages

| Page | Contents |
|---|---|
| `index.html` | Hero, tagline, verified account stats (1,064 followers / 6,406 likes, as of 8 Dec 2026), latest episodes, platform teaser, honest TikTok-connection status |
| `about.html` | What the brand is, Birmingham (0121 dialling code), what it makes, how the channel is run |
| `episodes.html` | All 8 verified episodes with titles + view counts; characters Kieran, Laya/Layla, Mashtag, Cat in the Hat — descriptions grounded only in episode titles |
| `platform.html` | The growth operations platform: features, rules (organic only, official OAuth only, honest numbers, permission first), technology, and a plain statement that TikTok integration is **pending approval, not live** |
| `contact.html` | TikTok as the live contact route; contact form clearly marked as not yet connected (disabled submit) |
| `privacy.html` | Privacy policy: no analytics, no trackers, no cookies, form not collecting data yet |
| `terms.html` | Terms: content ownership, no TikTok affiliation, platform is internal-only, no fake-engagement services |

## Design

- Dark theme, yellow/black hazard-tape accent (matches the brand logo), SVG-only branding.
- Mobile-first, responsive, system font stack, no JavaScript, no external requests.
- English throughout (TikTok reviewers read English).
- No fake claims: no invented follower counts, no fake testimonials, no TikTok
  approval/partnership claims, no stock photos presented as brand art, no generated
  episode stills.

## Hosting — GitHub Pages (free)

**Intended URL:** `https://aroa73673-cmd.github.io/0121-chaos-club/`

**Publish steps (manual — nova `gh` cannot create repos, do not create the repo
yourself):**
1. Create a new **public** GitHub repository named `0121-chaos-club` under
   `aroa73673-cmd` (via github.com in a browser, signed in as the user).
2. Upload/push the entire contents of this directory (`~/workspace/chaos-club-website/`)
   to the repository's `main` branch (root of the repo, including `.nojekyll`).
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a
   branch → Branch: `main`, Folder: `/ (root)` → Save.**
4. Wait for GitHub Pages to build (usually under a minute), then open
   `https://aroa73673-cmd.github.io/0121-chaos-club/` and confirm all pages load.
5. Once live, use that URL as the **Website URL** in the TikTok developer app
   (return the "Im Just Brum Studio" app to Draft, update the URL, resubmit —
   or create a fresh 0121 Chaos Club app with this URL from the start).

## Tests

Run locally (see `STATUS.md` in this directory for the recorded results):
- `python3 -m http.server` + `curl` every page → all HTTP 200.
- Internal-link check: every `href` to a local file resolves to a file in this directory.
- HTML structure validation via Python `html.parser` (well-formed, matching tags).
- Mobile viewport: every page carries `<meta name="viewport" …>`; CSS is mobile-first
  (single column under 640px).
- Content audit: no placeholder text, no lorem ipsum, no invented statistics,
  no TikTok-approval claims.

## What this site does NOT do

- It does not submit anything to TikTok and does not touch the "Im Just Brum Studio" app.
- It does not collect visitor data (see Privacy Policy).
- The contact form is intentionally disabled until a backend route exists.
