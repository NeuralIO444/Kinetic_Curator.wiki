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

Inspired by the working method of Joshua Davis and the generative algorithms of the demoscene — **"curated chaos."** You set the parameters (layout, assets, palette); a deterministic seed drives the rest. Live audio, bio-drives, and an autonomous Evolve engine keep it moving without ever losing reproducibility — the full project JSON is the reproducible unit.

The central thesis: **the governor is the curator.** Not a safety valve — a taste. When resources run short it decides what survives, guided by two opposing forces: the Teenage Engineering enforcer ("what can we afford?") and the Davis curator ("what's worth keeping?"). The tension between them is the product. Read the full story in [The Idea](Philosophy-Manifesto).

---

## The instrument at a glance

- **One WebGL2 renderer** — the live canvas runs the real GPU pipeline, so what you play is what renders. The old SVG live canvas is gone. 60 FPS is the bar.
- **Engine Spine Architecture** — disciplined core loop improvements spanning invariant `dt` clocks, seamless atlas presentation during bakes, critically damped heading springs, live GPU mask tinting, and single-world divergence-free curl wind. Spines A–F are merged and closed; several post-ship regressions were found and fixed, including a real GPU perf cliff. (See [Engine Spine Roadmap](Engine-Spine-Roadmap)).
- **Physical Patch Dialects (FIELD / FEED / MOD)** — content layers interact physically: same-frame particle attraction wells (FIELD), delay-1 flow field sampling (FEED), and real-time motion metrics driving target glow, fade, and displacement (MOD).
- **FX layers** — Photoshop-style adjustment layers: each one affects everything below it, and stacked FX compose honestly (up to 4 FX tracks).
- **ACCUM trails** — GPU accumulation at half-res on Retina with velocity smear; halation, mip-bloom, stipple diffusion, chromatic edge offset; flow-advected/smoke-curled trails and multi-tap echoes; audio-reactive glow; silence is a true no-op.
- **Item-Level Chip Morph** — mode, palette, preset, and voice chips no longer cross-fade two rendered frames as pixels. Every particle stays alive through the switch and tweens its own position/scale/color toward the new layout; a nearest-same-asset heuristic pairs old items to new ones since there's no true identity across two placement algorithms. The GPU pixel dissolve still exists, scoped down to manual voice-MIX scrubbing only. Sliders feature exponential loop-clock damping springs.
- **Synthetic Biology & Bio-Drives** — organisms feature metabolism, fatigue, hunger-boosted cohesion, chemotaxis across a $64 \times 36$ dynamic scent field, grazer traits, and radial wing fans.
- **Davis engine** — beat arbiter (phrase / evolve / both), phrase loops, Evolve sets, morph transitions, phrase clock, continuous LFO life.
- **Colour authoring** — full palette reveal, slot edit / locks, harmony schemes, user palette library.
- **Capture & Export** — SNAP, RENDER FINAL (UNCAPPED), BATCH ×N, WebM REC (with ACCUM trails), project import/export, print desk on GPU readback.
- **Tape Pre-Flight & Hardening** — strict 4-content / 4-FX track caps; pre-flight evaluation refuses arming tracks if GPU load is >= 100% of the 60 Hz budget (`TAPE FULL`).
- **Over 80 Headless Selfchecks** — comprehensive regression testing across placement goldens, RNG channel isolation, WASM simulation parity, diff policies, and spine-specific assertions.
- **Four-panel consolidation, in flight** — the seven legacy panels (CANVAS/LAYOUT/LAYERS/ASSETS/STIMULI/DAVIS/OUTPUT) are merging down to four (issue [#248](https://github.com/NeuralIO444/Kinetic_Curator/issues/248)). BUILD (layout + layer stack) and the first slice of PLAY (Evolve chips + beat router) have shipped; ASSETS briefly moved to a drawer and was reverted after a play-test call. See [Architecture](Architecture-Composition-Root) for the current panel state.

---

## Explore the docs

| | |
|---|---|
| 💡 **[The Idea](Philosophy-Manifesto)** | The manifesto, the two adversarial dynamics, the taste system, the feature gate |
| 🏛️ **[Architecture](Architecture-Composition-Root)** | Composition root & panel registry, state/store slices, the governor-as-curator |
| 🍏 **[KC-1 Native Architecture](KC1-Apple-Silicon-Native-Architecture)** | Apple Silicon UMA, Metal compute kernels, ANE Core ML offload, Media Engine |
| 🚀 **[Building & Running](Building-and-Running-Web-and-Desktop)** | Complete build guide for Web (GitHub Pages) and macOS Desktop (Tauri .app/.dmg) |
| 🛡️ **[Live Hardening & Tape](Architecture-Live-Hardening)** | Tape pre-flight checks, 4-track caps, present-during-bake, load shedding ladder |
| ⚡ **[Engine Spine Roadmap](Engine-Spine-Roadmap)** | The sequential spine roadmap (Spines A through F shipped) |
| ⚙️ **[Engine & Kernel](Kernel-v1-Specification)** | Deterministic placement math, staged eval pipeline, SoA buffers, WASM fast path |
| 🌪️ **[RNG & Noise Modules](Engine-RNG-and-Noise)** | 3D Simplex, fBm, divergence-free curl wind, shared world noise, channel PRNG |
| 🎨 **[Layout & Accumulation](Domain-Layout)** | GPU accumulation & compositing, physical patches (FIELD/FEED/MOD), mode dissolves |
| 🧭 **[Kinetics Glossary](Domain-Kinetics)** | CLOCK / LIFE / DYNAMICS / FIELDS / TRACKS / TRANSITIONS — the six-noun vocabulary for the loop |
| 🎵 **[Audio & Davis Engine](Domain-Audio-and-Davis)** | Audio ballistics follower, heading springs, layered life, bio-drives |
| 🧪 **[Testing & CI](Testing-and-CI)** | 80+ headless selfchecks, golden placement fixtures, WebGL diff harness |
| 📚 **[Tutorials](Tutorials-Overview)** | Four persona-driven walkthrough tracks — Davis homage, creative technologist, live VJ, open-source dev |

---

*New to the codebase? Start with [The Idea](Philosophy-Manifesto), then [Architecture](Architecture-Composition-Root). Want a guided walkthrough? Jump to [Tutorials](Tutorials-Overview).*
