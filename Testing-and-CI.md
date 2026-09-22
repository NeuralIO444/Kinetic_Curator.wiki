# Testing, Verification & CI Architecture

Reliability in live performance demands absolute mathematical determinism and robust regression coverage. Every push to `main` must pass a comprehensive suite of headless selfchecks and visual parity validations.

---

## 1. Headless Selfcheck Suite (`npm run selfcheck`)

The engine features over **80 dedicated selfchecks** executing directly in Node.js with zero browser dependencies:

- **Mathematical Determinism:**
  - `goldenPlacement.selfcheck.mjs`: Asserts bit-identical SHA-256 hashes for canonical placement seeds across base, displacement, stratified, and noiseOffset modes.
  - `rng.selfcheck.mjs`: Verifies channel isolation across `dens`, `geo`, `attr`, `asset`, `color`, `noise`, and `dyn`.
  - `noise.selfcheck.mjs`: Tests simplex continuity, fBm bounds, and curl divergence properties.
- **Engine Spine Regressions:**
  - `spineC.selfcheck.mjs`: Verifies critically damped heading springs, `motionSmoothing` scaling, layered life phase drift, and audio silence no-op contracts.
  - `spineE.selfcheck.mjs`: Verifies loop-clock slider springs and continuous fractional particle count fades (the mode-dissolve half is superseded — see below).
  - `itemMorph.selfcheck.mjs`: Verifies the nearest-same-asset item matcher and position/scale/rotation/color blend that replaced the pixel dissolve for chip-triggered transitions (9 cases).
  - `spineF.selfcheck.mjs`: Verifies divergence-free curl wind ($\nabla \cdot \vec{v} \approx 0$), resolver-owned shared world noise with domain offsets, organism `vx`/`vy` item attribution, live displacement breathing, and mode `layers` band slipping.
- **Physics & Simulation:**
  - `particles.selfcheck.mjs`: Tests SoA particle simulation against the pre-SoA reference engine across 5 chaotic scenarios.
  - `swarmWasm.selfcheck.mjs`: Proves numeric fidelity between the Rust/WASM simulation fast path and the JavaScript engine ($< 10^{-12}$ position delta on step 1, $< 10^{-9}$ on step 10).
  - `bioDrives.selfcheck.mjs`: Verifies metabolism decay, chemotaxis scent climbing, pigment leaking, and grazer deposit/erode loops.
  - `contacts.selfcheck.mjs`: Verifies bounce, stick, swap, die, and breed collision responses.
- **Live Pipeline & Governor:**
  - `liveResolve.selfcheck.mjs`: Verifies FIELD, FEED, and MOD inter-track patches and safe fallback handling.
  - `governorCuts.selfcheck.mjs`: Asserts exact load shedding order and automatic restoration logic.
  - `costTiers.selfcheck.mjs`: Measures and validates declared vs actual GPU pass costs.

---

## 2. WebGL Parity & Visual Diff Harness (`gl/parity/`)

To prevent visual drift between WebGL implementations:
- **Offscreen Headless Verification:** Headless Chromium rendering validates WebGL shaders against reference software bakes.
- **Diff Policies (`diff.selfcheck.mjs`):**
  - Evaluates maximum per-pixel delta and fraction of affected pixels.
  - Strict tolerance for determinism regressions; perceptual tolerance for platform-dependent floating-point rounding.

---

## 3. Preflight & PR Requirements

Per repository rules (`AGENTS.md`):
- `npm run selfcheck` must be 100% green before opening a pull request.
- Golden placement hashes cannot be weakened or altered to land visual changes.
- New engine capabilities must provide dedicated selfcheck assertions demonstrating correctness and invariance.
