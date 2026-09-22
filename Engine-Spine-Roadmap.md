# Engine Spine Roadmap & Architecture

The Engine Spine represents a disciplined sequential overhaul of the core rendering, timing, and physics loop in Kinetic Curator, executing the roadmap defined in `docs/ENGINE_PLAN.md`.

---

## 1. Spine Overview & Status

| Spine | Focus | Status | Key Mechanism |
|---|---|---|---|
| **A** | **dt Clock & Loop Time** | **Shipped** | Replaced `Date.now()` with loop-owned `dtSec` and accumulated `loopTimeMs`. 30 vs 60 FPS and tab switches preserve flock speed and damping. |
| **B** | **Skip Missing Atlas Cell** | **Shipped** | Renderer safely skips unbaked texture cells without throwing; live canvas never freezes during palette or chip switches. |
| **C** | **Heading Springs + Ballistics** | **Shipped** | Critically damped heading with `motionSmoothing`, audio ballistics envelope followers, and per-agent phase offsets for organic life. |
| **D** | **Live Mask Tint** | **Shipped** | GPU instance tinting with 60 FPS swatch crossfading via mask shaders; stills baker remains hex-based. |
| **E** | **Mode Dissolve + Slider Springs** | **Shipped** | Mode transitions ride the `paletteMix` framebuffer dissolve (`mixWithHold`); loop-clock exponential damping springs on sliders; float particle counts with continuous alpha fading. |
| **F** | **One Weather (Shared Noise + Curl Wind)** | **Shipped** | Single resolver-owned `createNoise(projectSeed)`; domain offsets per track; divergence-free `curl2` wind default; live displacement offset pass; organism `vx`/`vy` driving MOD. |
| **G** | **Buffer Hygiene & Instancing** | *Parked* | Reused `Float32Array` VBO sub-data updates; piggyback on instance passes. |

---

## 2. Detailed Technical Breakdown

### Spine A — dt Clock & Invariant Physics
- **Problem:** Physics integrated across arbitrary timestamp differences (`Date.now()`), causing agents to jump when switching browser tabs and behave differently on 30 Hz vs 60 Hz screens.
- **Solution:** Swarm physics and noise functions now integrate strictly against loop-accumulated milliseconds `loopTimeMs` and frame delta `dtSec`. Flock dynamics remain invariant regardless of render speed.

### Spine B — Present During Atlas Bake
- **Problem:** When an operator clicked a new palette or voice chip, missing atlas cells caused the loop to pause or return `buildFrame === null` for up to a second.
- **Solution:** `renderer.mjs` safely skips instances whose atlas cell is not yet ready, while the animation loop continues presenting valid cached cells until the background bake completes.

### Spine C — Organic Springs, Ballistics & Layered Life
- **Problem:** Direction changes snapped abruptly, audio hits were unbuffered, and agents breathed in rigid lockstep.
- **Solution:**
  - Angular velocities smoothly rotate toward headings via critically damped second-order springs ($\lambda = 14 \times \text{lambdaScale} \times \text{dtSec}$).
  - `audioBallistics.mjs` adds calibrated attack/release time constants and peak-hold detection.
  - Per-particle `seedOffset` values offset individual breathing and wing phases.

### Spine D — Live Mask Tinting
- **Problem:** Color transitions historically required static rebakes of every texture swatch combo.
- **Solution:** Instance vertex and fragment shaders (`QUAD_VS` / `QUAD_FS`) apply live tinting directly on the GPU, allowing MIX sliders to crossfade colors at full 60 FPS.

### Spine E — Mode-Chip Pixel Dissolve & Slider Springs
- **Problem:** Switching from `grid` to `swarm` or changing slider values produced abrupt visual cuts.
- **Solution:**
  - Mode switches ride the `paletteMix` GPU framebuffer hold, crossfading between geometries seamlessly over the MIX duration.
  - Parameter sliders feature exponential damping springs on the loop clock with clean integer rounding at rest.
  - Particle count supports floating-point quantities, smoothly fading the fractional agent's alpha during spawn and death.

### Spine F — One Weather: Shared Noise, Curl Wind & Organism MOD
- **Problem:** Different tracks minted disconnected noise worlds, flock trails collapsed into compression sinks, live displacement was frozen to a seed slice, and HYPE organism tracks were inert when patched to MOD.
- **Solution:**
  - The live resolver owns a single `worldNoise` instance from `projectSeed`; tracks share the climate through domain offsets (`seedOffsets.noise`).
  - Swarm physics defaults flock, murmuration, and mold to divergence-free `noise.curl2(...)` wind forces.
  - Live displacement updates as a non-destructive runtime offset pass using `loopTimeMs`, domain-warping the 5 bands of mode `layers`.
  - Organism items emit real `vx` and `vy`, enabling HYPE tracks to actively modulate target tracks via the MOD patch.
