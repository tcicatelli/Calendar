# Continuity — Brain Animation

A self-contained, looping brain-network animation built to the layered spec:

> *Static brain as the base. **GSAP** for the timeline, **tsParticles** for the
> network/ambient field. Procedural layers generated over the brain, orbiting
> LLM icons, and a bloom pass — animating opacity / glow / scale / blur /
> rotation per the phase storyboard.*

Open `index.html` in any modern browser. No build step, no internet required —
GSAP and tsParticles are vendored in `vendor/`.

## The 6-phase storyboard

| # | Phase        | Caption                                            |
|---|--------------|----------------------------------------------------|
| 1 | ORIGIN       | Pure potential. Continuity awakens.                |
| 2 | FORMATION    | Structure emerges. Signals begin to connect.       |
| 3 | ACTIVATION   | Networks ignite. Intelligence comes online.        |
| 4 | CONNECTION   | Connected to the models that extend your mind.     |
| 5 | INTEGRATION  | Boundaries dissolve. Context flows everywhere.     |
| 6 | CONTINUITY   | Always on. Always learning. Always with you.       |

The timeline loops seamlessly back to ORIGIN.

## Layer map

| Layer | What it is | How it's done |
|-------|------------|---------------|
| 1 | Static brain base | Radial-gradient glow + an origin "seed" flare (`#brainBase`). With no brain PNG shipped, the glowing node-cloud below *is* the brain silhouette. |
| 2 | Nodes | Procedural point-cloud rejection-sampled inside a brain silhouette (union of ellipses), revealed outward from the seed. |
| 3 | Synaptic links | Near-neighbour links between nodes, opacity-keyed per phase. |
| 4 | Signal pulses | Travelling dots animated along each synapse during ACTIVATION+. |
| 5 | Orbiting LLM icons | DOM chips on an elliptical orbit, rotating and tethered to the network (CONNECTION). |
| 6 | Context field | tsParticles ambient particle/link field that expands in INTEGRATION. |
| 7 | Bloom pass | A blurred, brightened copy of the network canvas (`#bloom`, `screen` blend). |

GSAP drives a single master timeline that tweens one state object
(`reveal / nodeGlow / linkOpacity / pulse / bloom / hue / dissolve / breathe /
orbit / ambient / seed`); a `requestAnimationFrame` loop renders the canvas
from that state each frame. A violet→cyan hue sweep tracks the phases, and
`prefers-reduced-motion` collapses the durations.

## Files

```
index.html                              # the animation (single file)
vendor/gsap.min.js                       # GSAP 3.12.5 (MIT-style, Webflow)
vendor/tsparticles.slim.bundle.min.js    # tsParticles 3.5.0 (MIT)
```

## Controls

- **↻ Replay** — restart the timeline
- **❚❚ Pause / ▶ Play** — pause or resume
