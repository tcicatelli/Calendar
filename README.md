# TMC Brain — Continuity Hero

A premium, subtle, calm dashboard hero animation for **TMC Brain** — quiet,
intelligent, always on. All motion is layered *over* the static brain image;
the brain itself is never redrawn or altered.

## This is a drop-in folder

Everything lives in **`public/dashboard/hero/`** and is self-contained:

```
public/dashboard/hero/
  index.html                       # the hero (open this)
  brain-base.png                   # <- your wireframe brain goes here
  gsap.min.js                      # timing / orchestration (vendored)
  tsparticles.slim.bundle.min.js   # ambient field (vendored)
```

Copy the contents of `public/dashboard/hero/` into your project's matching
folder (`railway-v1/public/dashboard/hero/`). The hero loads the brain from
its neighbour file **`brain-base.png`**, so once your real PNG is in that
folder it's used automatically — nothing to edit.

> Until `brain-base.png` is present, the hero draws a procedural wireframe
> brain as a stand-in so the page is never empty.

## Layer architecture

| Layer | Element | Behaviour |
|-------|---------|-----------|
| 0 | Structural brain | Static `brain-base.png` (or fallback wireframe). Never modified. |
| 1 | Ambient field | tsParticles — very low-density, low-opacity, slow drift only. |
| 2 | Signal paths | One soft light-trail at a time, provider ↔ brain, ~1.2s, every 10–20s. |
| 3 | Neural activity | Sparse synapse twinkles inside the brain, 1–3/sec, random, organic. |
| 4 | Brain glow | Soft breathing halo, ~13s cycle, 1–2% scale, subtle palette colour drift. |
| 5 | Provider nodes | LLM icons in a relaxed ring. No spin. Minimal drift + gentle hover only. |
| 6 | UI / labels | Static brand line, status, caption. No auto-changing titles. |

## Motion doctrine

- The brain breathes slowly; everything else stays very calm.
- No constant rotation, no orbital spin, no dramatic transitions, no animated titles.
- Light communicates; movement is minimal. Should never feel distracting if left open for hours.
- `prefers-reduced-motion` disables all motion and shows a calm static state.
- Targets 60fps on modern hardware.

## Color palette

`#0B0F1A` bg · `#141A2B` surface · `#1E2750` surface-alt · `#3B82F6` primary ·
`#7C3AED` violet · `#00D4FF` cyan · `#FF5CC8` magenta (rare) · `#A5B4FC` soft
text · `#64748B` muted · `#FFFFFF` highlight (sparing).
