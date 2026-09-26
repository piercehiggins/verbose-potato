# Rhythm Kitchen — design system & project notes

Rhythm Kitchen is an online music publication that curates YouTube playlists
across electronic music genres, with hand-picked track/mix commentary from a
curator voice. This repo is the durable home for the project's design
direction; the actual mockups currently live as Claude Artifacts (see
"Where the design lives" below) and have not yet been ported into shippable
site code.

## Where the design lives

- **Design mockup** (primary deliverable): `rhythm-kitchen-design.html`,
  published as a Claude Artifact. Single continuously-evolving file covering
  logo exploration, favicon iterations, accent-colour options, the homepage,
  and both genre rooms. Treat this as the source of truth for current
  layout/token decisions — this CLAUDE.md summarizes it, but the artifact is
  more current on visual detail.
- **Brand guide**: `rhythm-kitchen-brand-guide.html` (logo usage, colour
  tokens, type roles, genre accent system, voice/content guidelines).
  **Stale**: still describes the earlier 3-genre structure and the original
  homepage layout — needs a pass to match the v8 two-room gateway design
  before it's trustworthy.
- **Launch roadmap**: `rhythm-kitchen-roadmap.html` (stack recommendation,
  sync architecture, launch sequence).
- **Downloadable package**: `rhythm-kitchen-package.zip` /
  `rhythm-kitchen-package/` — an earlier snapshot for local editing.
  **Stale** relative to the current design; do not treat as current.

None of the above are checked into this repo yet — they exist only as
Claude Artifacts / session scratchpad files. If you're picking this project
back up in a fresh session, ask for (or re-publish) the artifact URLs.

## Structure

Two genre "rooms", not three — Drum & Bass was cut and Techno folded into
Deep House, based on the user's real playlists:

- **Deep House & Techno** — accent `--deep-house` (`#c97a54`, dusty
  terracotta)
- **House** — accent `--house` (`#9c5b73`, dusty plum)

Each room has a **Tracks / Mixes toggle**:
- **Tracks** — short, individual tracks. Disc-and-sleeve filmstrip pattern,
  up to 50 tiles shown (not full infinite scroll — the user explicitly
  rejected infinite scroll as bad UX but wanted more than the original 5).
- **Mixes** — long-form DJ sets (~60+ min). Simpler list-and-play treatment
  (`.mix-card`), not the disc filmstrip.

The **homepage** is a two-room gateway/chooser, not a player: large
`.room-card` links (one per room) with credit-sheet-style metadata and a
tilted disc+sleeve hero, linking via in-page anchors (`#room-dhtc`,
`#room-house`) to the corresponding room section. It intentionally does not
carry its own now-playing dock or featured track — that content lives inside
the rooms so the homepage doesn't read as belonging to one genre.

Reference sites the homepage direction was built from: A24's "Backrooms"
site (tilted disc as the whole visual argument, credit-sheet hairline
metadata) and Jacob How's portfolio (blurb beside the logo mark, room/section
choice up front).

## Design tokens

```
--ink: #0a0a0b            base ground (graphite-black, not pure #000)
--surface: #141416
--surface-2: #1b1b1e
--line: #232326
--paper: #edebe6          primary text
--paper-dim: #b9b7b1      secondary text
--muted: #86868c

--signal: #d9a44a         homepage-neutral accent — muted brass
--signal-dim: #8a6c3a

--deep-house: #c97a54     Deep House & Techno room accent (dusty terracotta)
--house: #9c5b73          House room accent (dusty plum)
--techno: #9ba3ac         retired (Techno folded into Deep House & Techno)
--dnb: #c23b2e            retired (Drum & Bass room removed)

--font-display: "Bricolage Grotesque"
--font-body: "Newsreader"
--font-mono: "JetBrains Mono"
```

Deliberately single-theme (dark/late-night is the brand's identity, not a
preference), so there's no light-mode variant.

Accent colour approach: **Option 1 — per-genre accents** (confirmed). The
same colours used for room theming double as the vinyl disc tint in each
room's filmstrip, so genre separation is visible in the artwork itself, not
just in labels or active-tab colour.

## Signature component: disc + sleeve

The site's visual signature, used at three scales (homepage room-hero,
room-card thumbnails, and filmstrip tiles): a square sleeve with a coloured
disc peeking out behind it at an angle, tinted per the active room's accent
via `--disc-color`. On hover the sleeve straightens and lifts, the disc
rotates further out. Built after the reference sites above, not a stock
"card with shadow" pattern.

## Now-playing dock

Each room's Tracks and Mixes panels have a `.now-playing` dock above the
grid/list — a real, JS-wired now-playing bar (title, artist, curator note,
play/pause/prev/next) built after
[ausify.com.au's soundtrack picker](https://ausify.com.au/vibe/award-season-soundtrack).
Only the video frame itself is a placeholder in the mockup; production
playback should use the **YouTube IFrame Player API**
(`player.loadVideoById()`) — note browser autoplay-with-sound restrictions
require a prior user gesture.

**No like button** — user explicitly wants only play/pause/prev/next, no
engagement chrome.

Reusable JS pattern in the mockup: `initDock(opts)` for tracks,
`initMixDock(opts)` for mixes, `initRoomToggle(prefix)` for the Tracks/Mixes
switch — all generic over `{filmstripId/listId, prefix, tracks/mixes,
dockId, genreId}` so the same functions drive both rooms without per-instance
duplication. The homepage dock previously re-coloured itself per selected
track's genre; this was corrected back to a fixed neutral brass, then the
dock itself was removed in the v8 homepage rewrite. Keep the homepage
accent-neutral if this pattern is touched again.

## Logo

Mark (unchanged across all wordmark directions): circle + stem + diagonal,
bone stroke + brass diagonal accent, based on the user's own "R" monogram
reference.

Three wordmark directions were explored:
- **Direction A** — tracked uppercase, Hanken Grotesk
- **Direction B** — lowercase, Instrument Sans — **the user's confirmed
  choice**
- **Direction C** — mark-led, mono caption

**Open item / known inconsistency**: the site-wide `.wordmark` CSS class
used throughout the actual mockup lockups (site header, gateway top, footer)
currently renders Direction A's styling (uppercase Hanken Grotesk), not
Direction B (lowercase Instrument Sans, `.word-b` class) that the user
picked in the logo exploration section. If logo/lockup work resumes, fix
`.wordmark` to use Direction B's styling — this hasn't been corrected yet.

No final favicon has been confirmed — five iterations were explored
(two-tone baseline, single-colour bone, single-colour brass, heavier stroke,
stamped ring) but none picked.

## Content & curation rules

- Real playlist data only — track titles, artists, durations are pulled via
  the YouTube Data API v3 (`playlistItems.list`, `videos.list`), never
  invented.
- Curator commentary is written only for a **curated subset** of synced
  tracks, not every track — matching how a real curator would work. Each
  commentary line is grounded in WebSearch-verified facts about the
  artist/track (no invented claims), ~40-55 words, plain and specific, no
  hype, consistent tone across entries.
- "Prior picks" (an archive of tracks that have rotated out of the active
  set) should not overlap the currently-featured tracks.
- "View full catalogue" / "view full archive" links are placeholders in the
  mockup (no real routing exists yet) — they carry a `title` tooltip naming
  the real intended route (e.g. `/deep-house-techno/tracks`) rather than
  silently going nowhere.

## Security note

A YouTube Data API key was pasted directly into an earlier chat session for
this project and used for direct `curl` fetches. **Before any production
deployment**, restrict that key with an HTTP-referrer restriction in Google
Cloud Console — treat it as already exposed, not a long-term-safe secret.

## Design skills available in this environment

- `frontend-design` / `ui-ux-pro-max` / `impeccable` (installed globally) —
  use for any further visual design or frontend implementation work on this
  project. `impeccable` is the actively-maintained successor to Anthropic's
  own `frontend-design` skill (see https://impeccable.style).
- The `artifact-design` skill governs how Claude Artifacts get built/updated
  in this account — single-theme dark design, token system, anti-genericism
  process — and was followed throughout this project's mockups.
