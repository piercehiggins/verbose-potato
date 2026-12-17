# Phase 1 — Homepage creative concepts

Grounded in `reference-analysis.md` and `v12-vs-reference.md`. Visual comps (not just descriptions) for all three live in `design/concepts/` and were rendered and screenshotted with Playwright — not just coded blind. Screenshots:

- Concept A — `concept-a-desktop.png`, `concept-a-mobile.png`
- Concept B — `concept-b-desktop.png`
- Concept C — `concept-c-desktop.png`

All three use placeholder CSS-based "artwork" (gradient + grain/texture blocks) standing in for final imagery — no Higgsfield credits were spent generating final assets yet; that's a deliberate hold until a concept is picked (see note at the end).

---

## Concept A — Reference-led (recommended)

**Desktop**: One room at a time, full-bleed, stacked (scroll from Room 01 into Room 02) — not split side by side. 18 panels (up from V12's 12), 24rem/~384px squares (up from V12's 18rem/288px, approaching the reference's 400px), camera at `rotateX(-25deg) rotateY(-45deg)` matching the reference exactly, spacing tightened to approach the reference's density. Footer is now genuinely two separated layers — plain-flow copyright/contact text, with the pill nav floating fixed above it, not aligned into one row like V12 had it.

**Mobile**: A completely separate component, not the desktop scene shrunk — full-width, edge-to-edge, stacked cards with `border-radius: 0`, each carrying a title/artist overlay. This directly mirrors what the real reference actually does below 809.98px (confirmed from its source, not assumed).

**Artwork treatment**: Placeholder grain/texture blocks here stand in for what Room 01 (Deep House & Techno) should actually be — analogue textures, abstract geometry, industrial photography, architectural forms, terracotta/charcoal/steel, per brief §8. Room 02 (House) gets the same mechanism with a magenta/burgundy/amber accent swap (not built as a second full comp in this pass — the system is identical, only the palette and texture mood change, same as V12 already does for its two rooms).

**Typography/layout rationale**: Keeps the approved Bricolage/Newsreader/JetBrains Mono system and sentence-case labelling exactly as CLAUDE.md documents it. Layout is the reference's own: 3-column status bar, blurb-beside-mark, dominant artwork, corner device, floating pill — not a container-boxed hero.

**Motion concept**: Reuses V11/V12's already-correct two-spring physics engine (position spring + velocity-derived camera-tilt spring) — that part doesn't need rebuilding, per the reference analysis. What's new: wheel input additively nudges the same position target the autoplay drives (matching the reference's hybrid time+wheel behaviour, which V12 didn't have), and the static "Room 01/02" corner tag is replaced with a genuine hover-triggered caption naming the hovered panel's track/artist — closer to what the reference's info panel actually does, rather than approximating its separate, unrelated awards badge.

**Implementation approach**: Extend the existing `initDepthCarousel` JS engine (already proven, already committed) rather than rewrite it — add wheel-handling, hover-caption wiring, and the new footer-layer split. Native CSS 3D transforms + a small hand-rolled spring loop remain sufficient; no case has emerged for GSAP/Motion or WebGL, per brief §10's instruction to justify any added dependency.

**Why recommended**: Closest to the brief's explicit priority, and the gap-list in `v12-vs-reference.md` is now substantially closed — scale, density, camera angle, motion input, and mobile composition all moved toward the measured reference values rather than impressionistic guesses.

---

## Concept B — Editorial record archive

**Desktop**: A masthead-led catalogue page — large Bricolage Grotesque wordmark-scale heading, a tight bento-free tile grid (not a 3D scene) of smaller artwork panels with visible title/artist captions, hairline rules between tiles. Motion is deliberately minimal: a quiet hover-lift per tile, nothing continuous.

**Mobile**: Not built this pass (time-boxed — Concept A got the mobile treatment since it's the priority). Would naturally collapse the grid to 1–2 columns; no 3D composition exists here to need a separate mobile rebuild, which is itself a point in its favour for engineering simplicity.

**Artwork treatment**: Same room palettes, applied to a denser tile grid rather than a handful of huge panels — better suited to a browsable catalogue feel, worse suited to "artwork as the dominant visual event on arrival."

**Typography/layout rationale**: Leans harder into the "editorial, tactile, restrained" register the brand guide/CLAUDE.md already describes, at the cost of the reference's spatial drama.

**Motion concept**: Hover-lift only. No carousel physics engine needed at all.

**Implementation approach**: Much simpler build than A — a CSS grid, no JS physics. Lowest engineering risk, lowest visual ambition.

**Where it falls short of the brief**: §7 explicitly asks for artwork as "the visual centrepiece, not a decorative background," with a "dominant, three-dimensional fan." A tile grid is closer to a catalogue page than an immersive entrance — it satisfies brief §8's editorial tone but not §7's spatial-immersion requirement.

---

## Concept C — Experimental listening rooms

**Desktop**: An orbital/radial metaphor instead of the reference's diagonal fan — discs meant to recede in a rotating ring around a centre point, viewed through a vignette. Boldest departure from the reference's literal composition, closest in spirit to its "camera in 3D space" idea.

**Honest result**: the current render does not achieve the intended "receding ring" read — the per-disc `rotateY/translateZ/rotateY-back` math left the discs reading as three large, nearly flat, overlapping circles rather than a visibly rotating depth ring. This is a real, acknowledged shortfall of this pass, not a hidden one — fixing it would mean reworking the per-disc transform order and probably widening the orbit radius substantially. Flagging this now rather than presenting a polished screenshot of something that doesn't yet do what it claims.

**Artwork treatment**: Conic-gradient placeholder discs; the orbital form factor would suit circular/disc-shaped artwork specifically (closer to literal vinyl), which is a different art-direction constraint than A/B's square panels.

**Why not recommended as-is**: Furthest from the brief's explicit priority (§15: "Concept A is the priority and must remain closest to the requested reference in composition"), and the specific mechanism attempted here needs more iteration before it's a fair comparison point. Worth keeping on file as a direction to revisit later, not worth your time evaluating in its current state.

---

## Recommendation

**Concept A.** It's explicitly what the brief asked to prioritise, it's the one built against the actual measured reference values rather than impression, and the gap list against V12 is now mostly closed rather than approximated. B is a legitimate, lower-risk fallback if you'd rather trade spatial drama for editorial restraint. C needs real further work before it's a fair third option — I'd rather tell you that than show you a polished render of something that doesn't do what it says.

## On real artwork

No Higgsfield credits have been spent yet. Once a concept is approved, generating a proper contact sheet (brief §8) for both rooms is a real, billable step — I'll quote the cost (images × model) before generating anything, per Higgsfield's own tool contract, rather than spend on your account without that confirmation.
