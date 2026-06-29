# liquid-glass-web

An agent **skill** for building Apple-style liquid/frosted-glass refraction on the
web that actually works **cross-browser** — Chromium, Safari (desktop + iOS), and
Firefox — with no flags and no fallbacks to maintain.

It's packaged as a [Claude Code](https://claude.com/claude-code) / agent skill
(`SKILL.md`), but the technique and reference code are useful to any web developer.

## The problem

After Apple shipped Liquid Glass, a wave of web demos tried to recreate it — and
nearly all of them only run in Chromium. They lean on an SVG filter over
`backdrop-filter` or the experimental HTML-in-Canvas API, and break everywhere else.

| Approach | Chromium | Safari | Firefox |
|---|:---:|:---:|:---:|
| SVG filter on `backdrop-filter` | ✓ | ✕ | ✕ |
| HTML-in-Canvas API | flag | ✕ | ✕ |
| **Displacement-map (this skill)** | ✓ | ✓ | ✓ |

## How it works

Don't blur what's *behind* the element — **displace the element's own rendered
pixels** with an SVG `feDisplacementMap`, driven by a small displacement map you
generate from the lens shape. Because displacement is a paint-time effect, the
live DOM under the lens stays selectable, scrollable, and clickable.

When there's no live DOM to bend — a canvas-drawn QR code, or a `<video>` Safari
refuses to filter — the **same map** feeds a WebGL shader instead. The renderer
changes with the medium; the refraction stays the same.

The hard part is Safari: filter-id caching, a source-graphic size ceiling, scoping
the specular pass, and the live-`<video>` limitation. `SKILL.md` documents each.

## What's inside

- **[`SKILL.md`](./SKILL.md)** — when to use it, the technique, the cross-browser
  support matrix, the gotchas, and a verify checklist.
- **[`reference.md`](./reference.md)** — implementation: the displacement-map
  generator (rounded-rect SDF + quarter-symmetry), a fresh-id SVG filter helper,
  and the WebGL shader for canvas/video.

## Install (as an agent skill)

Drop it into your agent's skills directory so the folder name is the skill name:

```bash
git clone https://github.com/jpoindexter/liquid-glass-web.git ~/.claude/skills/liquid-glass-web
```

Then your agent loads it on demand when a task matches the description (building
glass that must work outside Chromium). Or just read `SKILL.md` / `reference.md`
directly and adapt the code.

## Credits

Technique pioneered and documented by **[Aave Labs](https://aave.com)** in
*"Building Glass for the Web"*, inspired by **Apple's Liquid Glass** (WWDC 2025).
This repo is an independent synthesis written for reuse — all code here is original.

## License

[MIT](./LICENSE) © 2026 Jason Poindexter
