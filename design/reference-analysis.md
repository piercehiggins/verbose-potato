# Reference analysis — jcubhow.com (Jacob How)

**Status: live multi-viewport browser inspection was not possible this session.** Confirmed via three independent tools (`curl`, chrome-devtools-mcp, a correctly-launched headless Playwright browser) that this session's network egress policy rejects both `www.jcubhow.com` and `www.rhythmkitchen.online` outright (`connect_rejected, HTTP 403`). The proxy's own guidance is explicit: don't retry or route around a policy denial. Per the brief's own fallback clause, this analysis is built from two things, both real:

1. **The site's actual production source** — pasted into this project earlier: minified Next.js/Turbopack JS bundles (the depth-carousel component, its physics loop, the header/footer/nav components) and the real CSS (custom properties, breakpoints, component rules). Where a fact comes from here it's **exact**, not estimated.
2. **One surviving screenshot** — `design/references/jcubhow/jcubhow-homepage-fan-hero.webp` (desktop, ~1907×980 effective viewport). Everything else attached earlier (two Backrooms/A24 screenshots, a second Jacob How crop, a product-gallery reference) was lost to container resets and could not be re-fetched.

No tablet, mobile, or 1920×1080 screenshot of jcubhow.com exists in this session. No interaction recording exists. Those gaps are left open below, not filled with assumption.

---

## Facts from the real source code (exact)

**Carousel physics config** (`d` object, homepage media module):
```
perspective: 1900        cameraRotation: -45deg     cameraTilt: -25deg
cardSize: 400px          borderRadius: 8px          spacing: 128px
scaleMin: 0.6            scaleMax: 1.4              opacity: 0.9
layerCount: 2 × media.length (21 real items → 42 rendered layers)
playbackDepthMin: -768   playbackDepthMax: 1024
springStiffness: 100     springDamping: 30          hoverLift: 40px
autoAdvanceDelay: 5000ms stepDuration: 300ms        wheelSensitivity: 0.5
```

**What actually drives the motion** — this corrects an assumption from earlier passes:
- **Time-driven, not scroll-driven.** A `setInterval` every 5000ms sets a new spring target (`current + spacing`), eased in 300ms (quadratic in/out). It runs continuously, unprompted.
- **Wheel input also nudges it** — `deltaY × 0.5` is added directly to the position target. This is additive to the autoplay, not a replacement for it.
- **No drag/touch-drag handler exists in this code path.** Desktop interaction is hover (shows a card's title via a separate info panel) and wheel. There is no pointer-drag-to-spin.
- **Two cascaded springs, not one.** Spring 1 (stiffness 100, damping 30) chases the position target. Spring 2 — same constants — chases a camera-tilt target derived from spring 1's *velocity* (clamped to ±5, applied at reduced magnitude to `rotateX`/`rotateY` of the whole scene). The camera itself wobbles in response to how fast the ring is currently moving. **This is the same two-spring technique already reimplemented for Rhythm Kitchen's v11 carousel** — that part of the existing work is technically faithful to the real mechanism, not a guess that happened to look similar.
- **Depth → scale is linear and JS-authored, not left to perspective alone.** `scale = scaleMin + (normalizedDepth) × (scaleMax − scaleMin)`. CSS `perspective: 1900px` also contributes its own projection shrink on top. The two stack; the visible effect is not "pure" perspective.
- **z-index is forced explicitly per frame** (`Math.round(5000 + 10×depth)`), not left to `transform-style: preserve-3d`'s native depth sorting.
- **Layer count is doubled** (`2 × media.length`) purely for ring density — confirms a decision already made in Rhythm Kitchen's v12 pass (`layerMultiplier: 2`) was aligned with the reference's own approach, not an overcorrection.
- **Playback windowing**: a card's embedded video only autoplays while its depth sits inside a narrow band (`-768` to `1024`); outside it, the video pauses. A real performance technique, worth adopting if Rhythm Kitchen ever uses motion content instead of static art.

**The panels are not static illustrations — they're muted looping video.** Each card renders a `ViewportVideo`: a poster image until it scrolls near-view, then an autoplaying, muted, looped `.mp4` cover clip from one of Jacob How's actual music-video projects ("In Colour," "Silk Studies," "Violet Spiral," etc.), synced to a shared elapsed-time clock so they don't all restart from frame zero together. What reads in a still screenshot as flat colourful illustration is, live, a wall of silently playing motion graphics. This materially changes what "reimplementing the mechanism" means — the real centrepiece is motion-as-artwork, not colour-blocked panels.

**Header** — fixed, 3-column grid (`minmax(0,1fr) 24px minmax(0,1fr)`), translucent + `blur(10px)`, height ~66px. Left: live clock + "MIAMI" label — note the clock's actual `Intl.DateTimeFormat` timezone is `America/New_York`, not Miami's; the displayed city label and the real timezone powering it don't match. Center: 24×24 home-link mark. Right: a "Resume" link (external PDF), a "Music" dropdown button, and a "+" control (function not confirmed from the code shown). Breakpoint at 809.98px collapses the left column entirely on mobile.

**Bottom nav** is a *separate* fixed component from the carousel, not a floating twin of it: `position: fixed; bottom: 35.3px (23px mobile); left: 50%; translateX(-50%)`, pill-shaped, glass background. Five destinations, each carrying its **own** accent/fill colour pair (`--nav-accent`/`--nav-fill`) used only on hover; the active item gets solid paper background / ink text, no accent tint. This is a real "each destination has its own identity colour" pattern — structurally similar in spirit to Rhythm Kitchen's existing per-room accent idea, applied instead to nav destinations.

**The hover caption ("W. / Nominee" is not this)** — there IS a dynamic info panel (`carousel-information`), bottom-right, that fades in only while a card is hovered/focused (desktop, fine pointer only) and shows that project's title. **The vertical "W. / Nominee" badge is a separate, static, third-party awards-submission widget** (an Awwwards/FWA-style site-of-the-day badge), unrelated to the carousel's own logic. Earlier Rhythm Kitchen work built a static "Room 01/02" corner tag assuming it was replicating this badge's *slot*; it's closer to replicating the *badge* than the *hover caption* — worth deciding deliberately which of the two (if either) is worth keeping, now that the distinction is clear.

**Mobile is a genuinely different component, not a shrunk carousel.** Below 809.98px, `ResponsiveHomepageMedia` swaps to `.mobile-project-feed`: a plain vertical stack of full-width, edge-to-edge, 324px-tall cards (`border-radius: 0`), each with its own looping cover video and a bottom-left title overlay. No 3D, no perspective, no carousel code runs at all on mobile. This directly confirms the brief's own instruction (§12) — a deliberate mobile-specific composition, not a scaled-down 3D scene — is exactly what the reference itself does.

**Color tokens (from the real CSS):** `--color-ink:#121212` · `--color-paper:#fafafa` · `--color-chrome:#262362` (a saturated indigo, used as a translucent header wash) · `--color-text-muted:#fafafa99`. Type scale, spacing scale (`--space-1` 4px … `--space-12` 48px), and `--radius-media:8px` / `--radius-pill:99px` are all declared as custom properties, not hardcoded per component.

## Facts from the surviving screenshot (directly observable now)

- Roughly **13–14 panels** visible in-frame at once — inside the brief's own 10–16 provisional target.
- Confirmed square panels (consistent with `cardSize: 400` applied to both width and height).
- Diagonal sweep runs **lower-left (largest, nearest) → upper-right (smallest, fading into the dark background)** — consistent with `rotateY(-45deg) rotateX(-25deg)` applied to a pure-Z-translated stack.
- Panels are cropped by the viewport on **both the left/bottom edge and the upper-right**, not contained inside a frame.
- Footer text ("©2026 HOWAUBI" bottom-left, "jacob@jcubhow.com" bottom-right) sits visibly **below** the floating pill nav, not level with it — they're two separate layers (plain page footer vs. a fixed pill), where an earlier Rhythm Kitchen pass put copyright/contact and the pill in a single aligned row. Worth correcting if this composition is carried forward.
- The header's translucent band shows a subtle noise/grain texture under the blur — consistent with a decorative background pattern described in the CSS as a low-opacity "logo pattern" strip, not visible in the available source excerpt in enough detail to specify exactly.

## Not verified — explicitly open

- No tablet (768×1024) or mobile (390×844) screenshot of the real site exists in this session.
- No 1920×1080 screenshot exists (only the one ~1907-wide capture above).
- No interaction recording exists; the "feel" of the spring motion, hover lift, and wheel response is understood from source code, not watched.
- The exact visual content/behaviour of the header's "+" control is not confirmed.
- The exact pixel treatment of the header's grain/pattern strip is not confirmed beyond what the CSS class names imply.

## Design assumptions (flagged as such, not fact)

- That the "+" header control is a secondary menu toggle (plausible from position/sizing, not confirmed).
- That the awards badge's exact visual (ribbon vs. tag) matters to the composition at all — treated here as a borrowed accolade to deliberately exclude, not a device to copy.
