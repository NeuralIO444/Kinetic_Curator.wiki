<div align="center">

# ◈ Kinetic Curator

**A generative art instrument for live visual performance — one machine, on the GPU.**
React 19 + Vite + WebGL2. Curate the parameters, let the seed drive the chaos.

[![CI](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/ci.yml/badge.svg)](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/ci.yml)
[![Deploy](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/deploy-pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/LICENSE)
![Version](https://img.shields.io/badge/version-0.9.0-orange)

**[▶ Live Demo](https://neuralio444.github.io/Kinetic_Curator/)** · [Changelog](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/CHANGELOG.md) · [Open an Issue](https://github.com/NeuralIO444/Kinetic_Curator/issues/new)

</div>

---

## What is this?

Inspired by the working method of Joshua Davis and the generative algorithms of the demoscene — **"curated chaos."** You set the parameters (layout, assets, palette); a deterministic seed drives the rest. Live audio and an autonomous Evolve engine keep it moving without ever losing reproducibility — the full project JSON is the reproducible unit.

The central thesis: **the governor is the curator.** Not a safety valve — a taste. When resources run short it decides what survives, guided by two opposing forces: the Teenage Engineering enforcer ("what can we afford?") and the Davis curator ("what's worth keeping?"). The tension between them is the product. Read the full story in [The Idea](Philosophy-Manifesto).

## The instrument at a glance

- **One WebGL renderer** — the live canvas runs the real GPU pipeline, so what you play is what renders. The old SVG live canvas is gone. 60fps is the bar.
- **FX layers** — Photoshop-style adjustment layers: each one affects everything below it, and stacked FX compose honestly.
- **ACCUM trails** — GPU accumulation at half-res on Retina with velocity smear; halation, mip-bloom, stipple diffusion, chromatic edge offset; flow-advected/smoke-curled trails and multi-tap echoes; audio-reactive glow; silence is a true no-op.
- **VJ MIX** — palette chips recolor the live swarm and crossfade the running animation (0–8s dissolve, 0s cuts). Rapid clicks retarget the blend instead of flashing.
- **Honest blur** — multipass GPU blur; radius 0 is provably a no-op, ceilings are real and shown.
- **Davis engine** — beat arbiter (phrase / evolve / both), phrase loops, Evolve sets, morph transitions, phrase clock, continuous LFO life.
- **Colour authoring** — full palette reveal, slot edit / locks, harmony schemes, user palette library.
- **10 showcase presets** — palette + recipe + render proof each.
- **Capture** — SNAP, RENDER FINAL (UNCAPPED), BATCH ×N, WebM REC (with ACCUM trails), project import/export, print desk on GPU readback.
- **The chrome** — palette strip across the top (chips, harmony, shuffle, MIX); tape/status/performance bar below the view (tape readout, FPS, budget); KC-1 badge blooms on hover; the footer `?` is the single help entry.
- **Hardened for live sets** — the governor sheds load in a documented order and keeps a diary of every decision; every shader is proven in CI before it ships.
- **Taste system (Mac Studio)** — heavy thinking (taste training, semantic goldens, cost modeling) happens offline on Apple Silicon; the live instrument enforces from cheap exported artifacts. Bake heavy, evaluate cheap.

## Explore the docs

| | |
|---|---|
| 💡 **[The Idea](Philosophy-Manifesto)** | The manifesto, the two adversarial dynamics, the taste system, the feature gate |
| 🏛️ **[Architecture](Architecture-Composition-Root)** | Composition root & panel registry, state/store slices, the governor-as-curator |
| ⚙️ **[Engine & Kernel](Kernel-v1-Specification)** | Deterministic placement math, index-stable RNG channels, noise, kernel v2 |
| 🎨 **[Domains](Domain-Layout)** | GPU accumulation & compositing, palettes, audio & the Davis engine |
| 🧪 **[Testing & CI](Testing-and-CI)** | Shader harness as CI gate, selfchecks, run manifests, e2e smoke |
| 📚 **[Tutorials](Tutorials-Overview)** | Four persona-driven walkthrough tracks — Davis homage, creative technologist, live VJ, open-source dev |

---

*New to the codebase? Start with [The Idea](Philosophy-Manifesto), then [Architecture](Architecture-Composition-Root). Want a guided walkthrough? Jump to [Tutorials](Tutorials-Overview).*
