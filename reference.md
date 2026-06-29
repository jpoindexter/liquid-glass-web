# Liquid Glass — implementation reference

Adaptable skeletons. Tune constants to taste; the structure (and the gotchas
they encode) is the load-bearing part. Vanilla TS — port to your framework.

## 1. Displacement map generator (quarter-symmetry)

The map is a rounded-rectangle lens: neutral (128) in the flat center, bending
hardest at the rim. We compute only the **top-left quadrant** and mirror it into
the other three (negate X across the vertical axis, Y across the horizontal) — 4×
cheaper, which is what keeps regeneration inside the frame budget.

```ts
export type Lens = {
  lensW: number; lensH: number; borderRadius: number;
  scale?: number;      // overall bend strength (feDisplacementMap `scale`)
  curvature?: number;  // how fast the bend falls off from the rim inward (px)
  chroma?: number;     // per-channel offset for the colour fringe (0 = none)
};

// Signed-distance to a rounded rectangle, centred at origin.
function rRectSDF(x: number, y: number, halfW: number, halfH: number, r: number) {
  const qx = Math.abs(x) - (halfW - r);
  const qy = Math.abs(y) - (halfH - r);
  const ax = Math.max(qx, 0), ay = Math.max(qy, 0);
  return Math.hypot(ax, ay) + Math.min(Math.max(qx, qy), 0) - r;
}

/** Returns a PNG data URL whose R/G channels encode the bend. */
export function generateLensMap(lens: Lens): { url: string; scale: number } {
  const { lensW: w, lensH: h, borderRadius: r, curvature = 18 } = lens;
  const halfW = w / 2, halfH = h / 2;
  const canvas = document.createElement('canvas');
  canvas.width = w; canvas.height = h;
  const ctx = canvas.getContext('2d')!;
  const img = ctx.createImageData(w, h);
  const d = img.data;

  const put = (px: number, py: number, dx: number, dy: number) => {
    const i = (py * w + px) * 4;
    d[i] = 128 + dx; d[i + 1] = 128 + dy; d[i + 2] = 128; d[i + 3] = 255;
  };

  // Top-left quadrant only; mirror into the other three.
  for (let y = 0; y <= halfH; y++) {
    for (let x = 0; x <= halfW; x++) {
      const cx = x - halfW, cy = y - halfH;            // centre-relative
      const dist = rRectSDF(cx, cy, halfW, halfH, r);  // <0 inside, 0 at rim
      // Bend ramps up only in the `curvature` band just inside the rim,
      // pointing inward (toward centre). Flat centre stays neutral.
      const t = Math.max(0, 1 + dist / curvature);     // 0 in flat centre → 1 at rim
      const falloff = t * t;                           // ease — curved, not linear
      const len = Math.hypot(cx, cy) || 1;
      let dx = Math.round((-cx / len) * falloff * 127);
      let dy = Math.round((-cy / len) * falloff * 127);
      dx = Math.max(-127, Math.min(127, dx));
      dy = Math.max(-127, Math.min(127, dy));

      const xR = w - 1 - x, yB = h - 1 - y;
      put(x, y, dx, dy);          // top-left
      put(xR, y, -dx, dy);        // top-right  (negate X)
      put(x, yB, dx, -dy);        // bottom-left (negate Y)
      put(xR, yB, -dx, -dy);      // bottom-right
    }
  }
  ctx.putImageData(img, 0, 0);
  return { url: canvas.toDataURL('image/png'), scale: lens.scale ?? 10 };
}
```

## 2. Apply as an SVG filter — fresh id every update (Safari cache)

```ts
let seq = 0;
export function applyGlass(el: HTMLElement, lens: Lens) {
  const { url, scale } = generateLensMap(lens);
  const id = `glass-${seq++}`;                 // NEW id each time, or Safari freezes
  const ns = 'http://www.w3.org/2000/svg';
  const svg = document.createElementNS(ns, 'svg');
  svg.setAttribute('width', '0'); svg.setAttribute('height', '0');
  svg.style.position = 'absolute';
  svg.innerHTML = `
    <filter id="${id}" x="-20%" y="-20%" width="140%" height="140%"
            filterUnits="objectBoundingBox" color-interpolation-filters="sRGB">
      <feImage href="${url}" result="map" preserveAspectRatio="none"/>
      <feDisplacementMap in="SourceGraphic" in2="map" scale="${scale}"
        xChannelSelector="R" yChannelSelector="G"/>
    </filter>`;
  // Swap atomically: add new, point element at it, remove the previous svg.
  document.body.appendChild(svg);
  const prev = el.dataset.glassSvg;
  el.style.filter = `url(#${id})`;
  if (prev) document.getElementById(prev)?.closest('svg')?.remove();
  el.dataset.glassSvg = id;
}
```

**Moving the lens** (drag, toggle slide): do NOT call `applyGlass`. Translate the
element (or the filter region) with `transform`/`x` — the map is unchanged.
Only call `applyGlass` again when `lens` *shape* changes (resize, squish).

**Colour fringe (chroma):** run `feDisplacementMap` per channel with slightly
different `scale` (e.g. R at `scale+chroma`, B at `scale-chroma`), then recombine
with `feColorMatrix` + `feMerge`. Keep `chroma` small (~1–2px of `scale`).

**Specular/rim highlight:** overlay a lens-sized radial/linear highlight (a
pseudo-element or an `feSpecularLighting` pass **clipped to the lens rect**, not
the whole filter region — area drives cost).

## 3. WebGL path — canvas-drawn content or `<video>`

Safari won't run an SVG filter on a live `<video>` (GPU-composited, never reaches
the filter pipeline), and canvas pixels aren't DOM either. Same map, WebGL shader.

```glsl
// fragment shader — sample the source with the map's offset
precision highp float;
uniform sampler2D uSource;   // the rendered content (canvas tex / video frame)
uniform sampler2D uMap;      // generateLensMap() output, uploaded as a texture
uniform float uScale;        // == feDisplacementMap scale, in UV terms
uniform float uChroma;
varying vec2 vUv;
void main() {
  vec2 disp = (texture2D(uMap, vUv).rg - 0.5) * uScale;  // 0.5 == neutral 128
  // chromatic aberration: nudge channels apart along the displacement
  float r = texture2D(uSource, vUv + disp * (1.0 + uChroma)).r;
  float g = texture2D(uSource, vUv + disp).g;
  float b = texture2D(uSource, vUv + disp * (1.0 - uChroma)).b;
  gl_FragColor = vec4(r, g, b, 1.0);
}
```

```ts
// One renderer can read one source (e.g. the playing video) and draw many
// lenses from it — each control passes its own map + region.
const renderer = initRefraction(canvas, sourceTextureEl); // video or offscreen canvas
renderer.setLenses([playBtn, scrubBar, /* … each: {map, x, y, w, h} */]);
// Re-upload a lens's map only when its shape changes; on each video frame just
// redraw (cheap) reading the latest frame as the texture.
```

## Performance checklist

- [ ] Map regenerated on shape change only (not on move, not per frame while dragging)
- [ ] Quarter-symmetry in the generator
- [ ] Fresh filter `id` per map update (Safari)
- [ ] Specular/highlight pass clipped to the lens, not the filter region
- [ ] Refracted DOM kept small (Safari source-graphic ceiling)
- [ ] `prefers-reduced-motion`: static lens, no animated bend
- [ ] Tested in Safari (desktop + iOS), Firefox, Chromium
