# TMC Brain — Continuity Hero

A premium, subtle, calm dashboard hero animation for **TMC Brain**. The
experience is meant to feel like infrastructure: quiet, intelligent, always on.

Open `index.html` in any modern browser. No build step, no internet needed —
GSAP and tsParticles are vendored in `vendor/`.

## The base brain asset

The static structural brain is loaded from:

    public/assets/brain/brain-base-wire.png

Drop the provided wireframe PNG there (named exactly that). Until it's present,
the hero draws a procedural wireframe brain as a stand-in so the page is never
empty — swap in the real file and nothing else changes. The brain image itself
is never redrawn or altered; all motion is layered *over* it.

## Layer architecture

| Layer | Element | Behaviour |
|-------|---------|-----------|
| 0 | Structural brain | Static image (or fallback wireframe). Never modified. |
| 1 | Ambient field | tsParticles — very low-density, low-opacity, slow drift only. |
| 2 | Signal paths | One soft light-trail at a time, provider ↔ brain, ~1.2s, every 10–20s. |
| 3 | Neural activity | Sparse synapse twinkles inside the brain, 1–3/sec, random, organic. |
| 4 | Brain glow | Soft breathing halo, ~13s cycle, 1–2% scale, subtle palette colour drift. |
| 5 | Provider nodes | LLM icons in a relaxed ring. No spin. Minimal drift + gentle hover only. |
| 6 | UI / labels | Static brand line, status, caption. No auto-changing titles. |

## Motion doctrine

Restraint is the point:

- The brain breathes slowly; everything else stays very calm.
- No constant rotation, no orbital spin, no dramatic transitions, no animated titles.
- Light communicates; movement is minimal.
- `prefers-reduced-motion` disables all motion and shows a calm static state.
- Targets 60fps on modern hardware.

## Color palette

`#0B0F1A` bg · `#141A2B` surface · `#1E2750` surface-alt · `#3B82F6` primary ·
`#7C3AED` violet · `#00D4FF` cyan · `#FF5CC8` magenta (rare) · `#A5B4FC` soft
text · `#64748B` muted · `#FFFFFF` highlight (sparing).

## Files

```
index.html                               # the hero (single self-contained file)
public/assets/brain/brain-base-wire.png  # drop the real brain asset here
vendor/gsap.min.js                        # GSAP 3.12.5
vendor/tsparticles.slim.bundle.min.js     # tsParticles 3.5.0
```
