# Kernel Specification & Placement Engine

The pure calculation kernel (`app/src/engine/kernel/` and `app/src/engine/`) coordinates deterministic mathematics, placement sampling, particle simulation, and asset attribution with zero UI dependencies or React side effects.

---

## 1. Principles of the Kernel

- **Channel-Isolated PRNG:** Placement identity is locked: index `i` receives stable scale, rotation, alpha, asset selection, and color regardless of overall count or density changes. Channel isolation ensures that tweaking noise offsets does not shuffle asset identities.
- **Deterministic Seeding:** `(seed, seedOffsets, layoutParams)` always yields bit-identical compositions across runs.
- **Headless Execution:** Pure JS and WebAssembly execution suitable for headless batch rendering, regression checks, and offline studio export.
- **Golden Fixture Assertions:** CI verifies canonical SHA-256 hashes against `EXPECTED_HASH`, `EXPECTED_HASH_DISPLACEMENT`, `EXPECTED_HASH_STRATIFIED`, and `EXPECTED_HASH_NOISE_OFFSET` (`goldenPlacement.selfcheck.mjs`).

---

## 2. Staged Evaluation Pipeline (`engine/buildPlacements.js`)

To sustain 60 FPS under continuous modulation (audio swell, LFO life, slider springs), `buildPlacements.js` evaluates placements in discrete cached stages:

1. **Stage A & B — Geometry & Displacement:**
   - Evaluates base sampler coordinates and static fBm displacement.
   - Cached via `geometrySignature` (mode, count, seed, jitter, density, zTiers, bleed, canvas size, caGrid, displacement, noiseFreq, noiseSpeed).
   - Skipped entirely on pure attribute modulation frames.
2. **Stage C — Attributes (Scale / Rotate / Alpha):**
   - Pure arithmetic over unit ranges:
     $$\text{scale} = s_0 + u_{\text{scale}} \times (s_1 - s_0)$$
   - Evaluated every frame without touching geometry or hashing.
   - **Float Particle Count (Spine E):** Supports non-integer particle counts; the fractional particle's alpha scales continuously ($p_{\alpha} \times \text{frac}$) for seamless spawn and death fades.
3. **Stage D & E — Asset Binding & Color:**
   - Evaluates stable weighted asset picks and palette strategy mappings.
   - Cached via `bindSig` (active assets, palette, strategy, seed, seedOffsets).
4. **Pool Hit Optimization:**
   - When geometry and bind caches hit and overlap is active, the returned item pool is mutated in place, eliminating garbage collection pressure.

---

## 3. Particle System & Swarm Physics (`engine/particles.js`)

Swarm and organism tracks execute a high-performance Structure-of-Arrays (SoA) physics integrator:
- **Loop Clock & dt Integration (Spine A):** Updates integrate using true frame delta `dtSec` and loop-accumulated milliseconds `loopTimeMs` instead of `Date.now()`. Physics speed, turning rate, and damping remain invariant whether running at 30, 60, or variable refresh rates.
- **Critically Damped Heading Springs (Spine C):** Particle rotation tracks velocity vectors via second-order exponential springs:
  $$\lambda = 14 \times \text{lambdaScale} \times \text{dtSec}$$
  Smoothed via the `motionSmoothing` knob without jitter or instantaneous angular snapping.
- **Divergence-Free Curl Wind (Spine F):** Default wind for flock, murmuration, and mold uses `noise.curl2(...)`, preventing sink collapse and generating flowing ribbons under ACCUM.
- **Organism Velocity Tracking (Spine F):** Organism items (`_organismItems()`) emit `vx` and `vy` on all body segments, wings, and radial fans, enabling HYPE tracks to act as real-time modulation sources for MOD patches.

---

## 4. Rust / WebAssembly Fast Path (`engine/kernel/bake/`)

For offline still baking and batch export:
- The cloud swarm simulation is compiled from Rust to WebAssembly (`swarmWasm.mjs`).
- Evaluates at over $1.3\times$ native JS speed.
- Verified in CI to maintain hard numeric parity ($< 10^{-12}$ position delta on step 1, $< 10^{-9}$ on step 10) against the pure JS engine.
- Automatic scope gating falls back cleanly to the JS engine for organism modes, contact breeds, and live attractor interactions.

---

## 5. Attractor Field, Heroes & the Rhythm Layer (2026-10)

### Attractor field (`engine/kernel/field/attractors.js`, #1200)

A standalone, pure module following the kernel field contract (`{ kind, sample(nx, ny) -> 0..1 }` in normalized canvas space), so it composes with `combineFields` and the rejection samplers unchanged. Attractors are points with a radius and a falloff profile (`smooth` / `linear` / `gaussian`); multiple attractors compose by maximum. The field bends placement density toward the attractors: density pooling happens where the field runs high. Zero attractors is a provable no-op — the field samples exactly 1 everywhere, so combining it with any base field returns the base field's samples bit-for-bit. Tier 0: structural substrate, never shed.

**Heroes** are the second mechanism in the same module: a per-index flag for a handful of marks that break the field rules — larger scale, rotated against the prevailing direction. Scarcity is the point: the count is hard-capped (max 7), never a percentage. Selection and transforms are deterministic per seed, never per-frame.

Colonization (§6 of [Layout & Accumulation](Domain-Layout)) keeps its own attractor notion — the points its veins pursue. The two are not yet one module; this field is the candidate shared implementation, and the unification is proposed, not adopted.

### Field→channel modulation (`engine/fieldMap.mjs`, #1199)

Documented with the layout system it serves: [Layout & Accumulation §7](Domain-Layout). Kernel-side, the load-bearing facts are the hard gate (inactive config ⇒ items untouched, maths skipped) and determinism (seeded noise field; density derived from seeded positions; pure curves).

### Rhythm kinemes (`engine/kineme.js`, #1198)

The kineme pattern set is now `DRIFT / SWELL / THUMP / ORGANIC / CADENCE`. The last two are a different kind: they do not re-weight driver amounts but switch on a **rhythm placement layer** — a field over spacing, scale and rotation evaluated per placement. ORGANIC samples the shared Perlin field; CADENCE is a sine field (3 cycles, diagonal wavefronts, fixed per-channel phases). Rhythm is static per (seed, placement): it survives printing and mode switches, and the time-based driver patterns ride on top of it.
