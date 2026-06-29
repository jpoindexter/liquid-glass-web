---
name: liquid-glass-web
description: Use when building an Apple-style liquid/frosted-glass refraction effect on the web that must work in Safari and Firefox (not just Chromium), when a backdrop-filter glass effect looks right in Chrome but breaks elsewhere, or when refracting live DOM, a canvas, or a video through a glass "lens".
---

# Liquid Glass for the Web (cross-browser)

## Overview

Apple's Liquid Glass bends light through curved glass. The web version that
**works in every modern browser** does NOT blur what's behind the element. It
**displaces the element's own rendered pixels** with an SVG `feDisplacementMap`
driven by a procedurally generated displacement map. Live DOM stays selectable,
scrollable, and clickable because displacement is a paint-time effect — the
layout is untouched.

Core insight: **refract the real content, not a copy of the backdrop.** A `Glass`
lens bends a target (the element's content, or a highlighted pill / track fill you
hand it), so whatever sits under the lens stays legible.

> Technique pioneered and documented by Aave Labs ("Building Glass for the Web"),
> inspired by Apple's Liquid Glass (WWDC 2025). This skill is a synthesis for reuse.

## When to use / when not

- **Use** for switches, sliders, toggle groups, QR codes, video controls, nav
  chrome — anywhere you want tactile glass that must ship to Safari + Firefox.
- **Don't** reach for `backdrop-filter` + an SVG filter on the backdrop, or the
  HTML-in-Canvas API. Both are Chromium-only (Canvas is behind a flag). They look
  done in Chrome and break everywhere else.

| Approach | Chromium | Safari | Firefox |
|---|---|---|---|
| SVG filter on `backdrop-filter` | ✓ | ✕ | ✕ |
| HTML-in-Canvas API | flag | ✕ | ✕ |
| **Displacement-map (this skill)** | ✓ | ✓ | ✓ |

## The technique

1. **Generate a displacement map** sized to the lens (a small canvas → data URL).
   - R channel = horizontal bend, G channel = vertical bend.
   - Neutral mid-gray (`128,128`) = no displacement. **Everywhere outside the lens
     stays neutral**, so only the lens region moves.
   - Shape it as a rounded rectangle and **bend hardest near the edges, neutral in
     the center** — that edge falloff is what reads as a curved lens.
2. **Apply it as an SVG filter** on the glass element:

```html
<svg width="0" height="0"><filter id="glass-7a3f" x="-20%" y="-20%" width="140%" height="140%">
  <feImage href="data:image/png;base64,…the map…" result="map" preserveAspectRatio="none" />
  <feDisplacementMap in="SourceGraphic" in2="map"
    scale="10" xChannelSelector="R" yChannelSelector="G" />
</filter></svg>
```
```css
.glass { filter: url(#glass-7a3f); }   /* bends its OWN children's pixels */
```
3. **Finish the look** with two cheap passes: a faint per-channel offset for a
   color fringe (chromatic aberration) and a specular/rim highlight so the glass
   stays legible. The displacement is the heart; these are polish.
4. **No live DOM to bend?** (canvas-drawn QR, or a `<video>`) — feed the *same*
   map to a WebGL shader that samples the source texture with the map's offset.
   Same map, different renderer. See `reference.md`.

The `Glass` component API that falls out of this: `lens={{ lensW, lensH, borderRadius }}`,
a position `x`/`y` (0–1 across a track), and an optional `refractionTarget` (the
layer the lens bends, e.g. a highlighted option or a slider fill).

## Cross-browser gotchas (this is where the work is)

- **Safari caches filter output by filter `id`.** Change the map but keep the id →
  the glass freezes mid-motion. **Mint a fresh unique `id` on every map update.**
- **Regenerate the map only on shape change, never on move.** Moving the lens just
  shifts the filter region (`x`/`y`); the map is identical. Regenerate on
  resize/squish only — that's what holds frame rate while dragging.
- **Quarter-map symmetry.** A rounded-rect map is 4-fold symmetric. Compute only
  the top-left quadrant and mirror it (negate X across the vertical axis, Y across
  the horizontal). 4× cheaper — keeps per-frame regen in the frame budget.
- **Safari has a source-graphic size ceiling.** Past it, filters tile into
  mismatched blocks or drop entirely (limit varies by version/platform). Keep the
  refracted DOM small and simple; don't wrap a whole page.
- **Scope the specular pass to the lens, not the whole filter region** — its cost
  scales with area. (Reading a small lens-sized region also dodges the sub-pixel
  edge flicker the full-region highlight shows on Chromium.)
- **Live `<video>` can't be SVG-filtered in Safari** — WebKit composites video on
  the GPU and never hands those pixels to the filter pipeline. Use the WebGL path
  for video (sample the playing frame as a texture).

## Common mistakes

| Mistake | Fix |
|---|---|
| Blurring the backdrop instead of displacing own pixels | Use `feDisplacementMap` on `SourceGraphic` — keeps text selectable + works cross-browser |
| Reusing the filter `id` across updates | Fresh id every map change (Safari cache) |
| Rebuilding the map every animation frame | Only on shape change; moving = shift `x`/`y` |
| Filtering a `<video>` and wondering why Safari shows nothing | WebGL renderer reading the video as a texture |
| Wrapping a large layout in one glass | Stay under Safari's source-graphic ceiling |

## Verify

- Test in **Safari (desktop + iOS), Firefox, and Chromium** — the whole point is
  the non-Chromium browsers, where naive demos fail.
- Confirm text under the lens is still selectable and links clickable (proves
  you're displacing real content, not compositing a copy).
- Respect `prefers-reduced-motion`: drop the animated bend, keep a static lens.

Full implementation (map generator with quarter-symmetry, the chroma + highlight
passes, and the WebGL shader for canvas/video) is in `reference.md`.
