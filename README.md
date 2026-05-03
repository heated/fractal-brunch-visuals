# Homage to Abundance

Generative visuals built live for **Fractal Brunch · Homage to Abundance**, projected at the venue while people were mingling. One HTML file. No build step. Vibe-coded over the course of the brunch.

Open `index.html` (do not pip install anything, this is HTML) in a browser, click **⛶ Fullscreen**, and let it run. Scenes auto-rotate every ~8 minutes. Hands-off.

## Scenes

19 scenes cycle in this order:

1. **Phyllotaxis** — sunflower seed packing via the golden angle
2. **Fractal Flame** — weighted IFS with sinusoidal / spherical / swirl / horseshoe variations
3. **Living Voronoi** — drifting cell sites, breathing colors
4. **Newton fractal** — `z³ = 1` basins, slowly cycling colors
5. **Julia drift** — Julia set whose seed `c` traces a slow loop
6. **Sun cathedral** — radial light rays from a soft sun
7. **Strange attractor** — Halvorsen attractor projected to 2D
8. **Mandelbrot deep** — slow zoom into curated targets (seahorse valley, mini-brot, etc.)
9. **Sierpinski chaos** — chaos game IFS (random triangle/pentagon/hexagon variant)
10. **Spectrum bloom** — radial flower whose petals are the audio FFT
11. **Apollonian gasket** — recursive circle packing via Descartes' Circle Theorem
12. **Recursive bloom** — small grove of fractal trees that grow, bloom, shed, regrow
13. **Mandala** — 12-fold symmetric breath
14. **Flow field** — Perlin-ish particle drift in warm garden palette
15. **Murmuration** — boids with cohesion / alignment / separation
16. **Word garden** — fragments of the brunch's own description, drifting
17. **Bokeh** — soft floating orbs, sun through leaves
18. **Strategic Framework** — gentle, affectionate ribbing of the strategic-roadmap genre that was happening in the other room
19. **Lissajous** — woven harmonic threads

## Audio reactivity (optional)

Click **♪ Listen for music** to grant mic. Visuals respond to bass / mid / treble / beats. Tempo, brightness, and energy are inferred from the FFT and a small "vibe" line drifts on screen between scenes. No external services — mic only, no recording, nothing leaves the page.

When audio is off, the scenes still look right — they're designed to.

## Subtle text

Buzzword phrases occasionally drift across non-Roadmap scenes — corporate-science satire that gradually gives way to genuine warmth (`Phase 3: arrive`, `final deliverable: each other`).

## Controls

- **F** — fullscreen toggle
- **→** / **space** — next scene
- **←** — previous scene
- **mouse move** — show overlays (auto-fade after 2s)

## Architecture

One file. No deps. Plain canvas 2D. Each scene is an object with `init()` / `draw(t)` / optional `onResize()`. The scene rotator cross-fades 1.5s. Scene errors are caught and auto-skip rather than freezing the projector. State persists across reloads via `localStorage` so a meta-refresh doesn't dump back to scene 0.

## License

MIT.

---

*Built at Fractal Brunch · Homage to Abundance · 2026.*
*Slow, spacious. Here in the garden. Big, open. Boredom, finally. Shipped.*

<!-- v0.1.0 → v0.1.1 -->

## OKRs

- O1: Operationalize wonder.
- O2: Decommission entropy (in progress).
- KR1: ≥ 1 paradigm shifted.
- KR2: NPS of the cohort > 80.

## Stakeholder Map

- The bread
- The fig tree
- The cohort
- The afternoon

## Risks & Mitigations

- **Heat death of universe** — mitigated by ignoring it.
- **Bus factor** — the bus is full of friends.
- **Vendor lock-in** — only locked in to the present moment.

> *"Phase 3: arrive."* — the team
