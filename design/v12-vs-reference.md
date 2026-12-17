# What's actually wrong with V12, measured against the reference

Grounded in `reference-analysis.md`. Each line compares a real V12 value (from the published Artifact's source) against the real reference value, not an impression.

| Dimension | V12 (current) | Reference (real) | Gap |
|---|---|---|---|
| Card size | `18rem` (288px) | `400px` (`cardSize`) | Reference panels are ~40% larger relative to viewport |
| Camera angle | `rotateX(-22deg) rotateY(-40deg)` | `rotateX(-25deg) rotateY(-45deg)` | Close, but shallower on both axes — reference reads slightly more dramatic |
| Depth spacing | `190px` (`spacing`) | `128px` | V12 spaces panels further apart in Z for fewer, more separated cards; reference packs them denser |
| Layer count | 12 (6 tracks × `layerMultiplier: 2`) | 42 (21 items × 2) | Reference runs far more layers — a continuous ring, not a bounded fan |
| Motion driver | Time-only (spring chases a target that advances every 4.2–4.8s) | Time **and** wheel-additive, both driving the same spring target | V12 autoplays correctly but has no scroll-responsiveness at all |
| Scale-by-depth | CSS `perspective` projection only (no explicit scale curve) | `perspective` **plus** an authored linear `scaleMin 0.6 → scaleMax 1.4` curve layered on top | V12's size falloff is softer/less controlled across the depth range |
| Panel content | Static CSS gradient "disc + sleeve" | Autoplaying muted video loops of real project work | This is the single biggest gap in perceived sophistication — V12's panels are inert; the reference's are alive |
| Corner device | Static "Room 01 / 02" text tag | A third-party awards badge (unrelated to the carousel) **and** a separate hover-triggered info panel naming the hovered project | V12's tag was built assuming it replicated the badge's *slot*; it's actually closer to replicating the badge itself, which the brief says not to fabricate. The *hover caption* is the device actually worth adapting (named track/artist on hover — which V12 partially has via the `.room-now` line, just not hover-triggered) |
| Footer vs. pill nav | Single row: copyright / pill / contact all level | Two separate layers: plain-flow footer text, with the fixed pill floating above it, not aligned to it | Minor but real compositional deviation |
| Mobile | Same carousel markup at reduced card size (11rem) and camera position | A fully separate component: flat, edge-to-edge, no 3D, no perspective at all | V12 is "the desktop scene, shrunk" — exactly what the brief says not to do, and exactly what the reference itself avoids |

## Net read

V12's *physics* (the two-spring position/camera-tilt system) is already technically correct and matches the reference's actual mechanism — that part doesn't need to be rebuilt. What's missing is scale and density (fewer, smaller, more separated panels vs. a dense continuous wall), a second motion input (wheel), content that feels alive rather than inert, and a mobile experience that's its own design rather than a scaled-down version of the desktop one.
