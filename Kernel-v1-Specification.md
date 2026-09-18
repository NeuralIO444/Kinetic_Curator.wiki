# Kernel v1 Specification

The pure calculation kernel (`engine/kernel/`) handles deterministic math, layout distribution, and generative rules without any React dependency or UI side effects.

## Specifications

- **Index-stable channel RNG.** Placement identity is locked: scale / rotation / alpha / asset / color for index `i` do not reshuffle when count or density changes. Density skips and attributes use isolated RNG channels (`dens` / `geo` / `attr` / `asset` / `color` / `noise` / `dyn`).
- **Deterministic seeding.** Same seed → same composition, always. Seeds from 0.8 and earlier won't match pixel-for-pixel under 0.9 — re-curate favorites.
- **Headless execution.** Built to run headless batch renders and test suites cleanly.
- **Golden fixture:** `kernel.v1` (SHA-256 hash of canonical placement output, checked in CI).

## Kernel v2 (shipped internals)

The placement/swarm engine moved to **Structure-of-Arrays buffers** for higher particle counts:

- **SoA + staged eval (`buildPlacements.js`).** Geometry, displacement, attributes, asset bind, and color are separate cacheable stages — a per-frame effect (like audio-reactive scale) only re-runs the cheap attribute stage, not the whole pipeline. Geometry is skipped on pure life/modulation frames via a dirty-flag cache.
- **`EvalContext` ABI (`engine/kernel/evalContext.js`).** A documented `evaluate(ctx)` adapter over the existing kernel — the entry point the WebGL consumer uses.
- **Rust/WASM swarm bake.** The particle bake loop was rewritten in Rust and compiled to WASM (`engine/kernel/wasm/`), with the JS version as a fallback if WASM fails to load.
- **Golden hash stays `kernel.v1`.** The v2 buffer layout and the WASM bake are internal optimizations, not placement-math changes.

## Reproducibility

**Full project JSON** (OUTPUT → ↓ PROJECT) is the reproducible unit: seed, palette, layout, enabled assets, weight overrides, quality, layers. Audio, LFO life, and Evolve are live-only and not part of deterministic stills. Quality caps clamp how many placements draw (per layer).
