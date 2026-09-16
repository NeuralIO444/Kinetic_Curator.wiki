# Kernel v1 Specification

The pure calculation kernel (`engine/kernel/`) handles deterministic math, layout distribution, and generative rules without any React dependency or UI side effects.

## Specifications
* **Index-Stable Channel RNG:** Ensures object identities remain locked and deterministic across layout scaling and parameter adjustments.
* **Headless Execution:** Designed to support headless batch renders and test suites cleanly.

## Kernel v2 (in progress)
The placement/swarm engine is migrating to Structure-of-Arrays buffers for higher particle counts:
* **SoA + staged eval (`buildPlacements.js`):** geometry, displacement, attributes, asset bind, and color are separate cacheable stages — a per-frame effect (like audio-reactive scale) only re-runs the cheap attribute stage, not the whole pipeline.
* **`EvalContext` ABI (`engine/kernel/evalContext.js`):** a documented `evaluate(ctx)` adapter over the existing kernel, the intended entry point for a future Worker or WebGL consumer. No Worker exists yet — the live SVG path is synchronous per animation frame, and a postMessage round-trip would likely cost more than it saves at current particle counts.
* **Golden hash stays `kernel.v1`:** the v2 buffer layout is an internal optimization, not a placement-math change — `goldenPlacement.selfcheck.mjs`'s hash is unchanged.
* **Perf budgets (`engine/perf.selfcheck.mjs`):** informational, not yet CI gates. The swarm bake step is a known, accepted gap pending a Rust/WASM decision — see the repo's issue tracker.
