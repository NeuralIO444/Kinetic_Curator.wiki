<div align="center">

# ◈ Kinetic Curator

**A generative art engine & live visual performance instrument.**
React + SVG + a deterministic kernel — curate the parameters, let the seed drive the chaos.

[![CI](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/ci.yml/badge.svg)](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/ci.yml)
[![Deploy](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/deploy-pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/LICENSE)
![Version](https://img.shields.io/badge/version-0.9.0-orange)

**[▶ Live Demo](https://neuralio444.github.io/Kinetic_Curator/)** · [Changelog](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/CHANGELOG.md) · [Open an Issue](https://github.com/NeuralIO444/Kinetic_Curator/issues/new)

</div>

---

## What is this?

Inspired by the workflow of Joshua Davis and demoscene generative algorithms — **"curated chaos."** You set the parameters (layout grid, SVG assets, palette); a deterministic seed drives the rest. Live audio and an autonomous Evolve engine keep it moving without ever losing reproducibility — the full project JSON is the reproducible unit.

## Explore the docs

| | |
|---|---|
| 🏛️ **[Architecture](Architecture-Composition-Root)** | Composition root & panel registry, state/store slices, live hardening & the watchdog |
| ⚙️ **[Engine & Kernel](Kernel-v1-Specification)** | Deterministic placement math, index-stable RNG channels, noise, kernel v2 |
| 🎨 **[Domains](Domain-Layout)** | Layout & accumulation, the palette system, audio & the Davis engine |
| 🧪 **[Testing & CI](Testing-and-CI)** | Golden fixtures, the ~23-file selfcheck suite, e2e smoke |
| 📚 **[Tutorials](Tutorials-Overview)** | Four persona-driven walkthrough tracks — Davis homage, creative technologist, live VJ, open-source dev |

## At a glance

- **Live SVG engine** — Fibonacci, Grid, CA, Orbit, Flow, Swarm, Stratified layout modes
- **Multi-layer compositing** — independent mode/params/assets per layer, per-layer blend + opacity
- **Audio-reactive + Davis engine** — mic-driven scale/alpha, time/beat Evolve, morph transitions, phrase clocks, continuous LFO life
- **Colour authoring** — full palette reveal, slot edit/locks, harmony schemes, user palette library
- **Organisms** — moth-style hype bodies, bilateral wings, baked drop→petal animation ladders
- **Export** — SNAP, RENDER FINAL (optional UNCAPPED), BATCH ×N, ACCUM trails, WebM record
- **Studio (offline)** — headless render farm: Node kernel → SVG → resvg → PNG/MP4
- **Hardened for live sets** — a state firewall, nested fail-soft rendering, and a two-tier performance watchdog keep a 40-minute set alive through a poisoned project or an FPS cliff

**Stack:** React 19 + Vite 8 · Zustand slices + typed event bus · a pure deterministic kernel (`engine/kernel/*`) · Canvas API + MediaRecorder export

---

*The sidebar has the full page index. New to the codebase? Start with [Architecture](Architecture-Composition-Root). Want a guided walkthrough instead? Jump to [Tutorials](Tutorials-Overview).*
