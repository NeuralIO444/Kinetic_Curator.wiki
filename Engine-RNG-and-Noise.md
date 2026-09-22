# RNG & Noise Modules

Procedural variation in Kinetic Curator is driven by deterministic, channel-isolated pseudo-random number generators and 3D Simplex noise with fractal Brownian motion (fBm) and divergence-free curl vectors.

---

## 1. 3D Simplex Noise, fBm & Curl (`engine/noise.js`)

The engine uses a seeded 3D Simplex noise implementation:
- **`createNoise(seedValue)`**: Constructs an isolated instance with its own permutation table derived from `seedValue` (no shared mutable state).
- **`noise3D(x, y, z)`**: Returns smooth simplex noise in `[-1, 1]`.
- **`fBm3D(x, y, z, octaves=4, lacunarity=2.0, gain=0.5)`**: Multi-octave fractal Brownian motion used for terrain displacement, geological layering, and organic textures.
- **`curl2(x, y, z, eps=0.5, out=null)`**: Finite-difference 2D curl of scalar fBm potential:
  $$\vec{v} = \left(\frac{\partial \psi}{\partial y}, -\frac{\partial \psi}{\partial x}\right)$$
  The resulting vector field is mathematically **divergence-free** ($\nabla \cdot \vec{v} = 0$), preventing particles from collapsing into artificial sinks or blobs. Supports an optional `out` parameter for zero-allocation performance inside high-frequency animation loops.

---

## 2. One Shared World Noise (`gl/liveResolve.mjs`)

As specified in **Spine F** of the engine roadmap:
- The live resolver owns a single `worldNoise = createNoise(projectSeed || 444)` instance cached across frames.
- **Shared Weather Across Tracks:** Rather than each track minting a separate universe, all live swarm tracks share the same climate.
- **Domain Offsets:** Each track offsets the noise domain spatially via its sub-seed stream (`seedOffsets.noise * 100`). Track coupling (such as FIELD or FEED patches) acts within a single coherent physics world rather than two disconnected planets.

---

## 3. Curl Wind vs. Point Wind in Swarm Physics (`engine/particles.js`)

Swarm dynamics support two wind modes:
1. **Divergence-Free Curl Wind (`curl`):**
   - Default for **flock**, **murmuration**, and **mold**.
   - Samples `noise.curl2(...)` to create flowing ribbons under GPU accumulation (`ACCUM`) without sink clustering.
2. **Pointing Wind (`point`):**
   - Default for **scatter** and **cruise** HYPE modes where chaotic dispersal and compression sinks are intentional.
   - Samples `noise3D -> angle` with magnitude modulation.
3. **Explicit Override:** Operators can explicitly specify `windMode: 'curl' | 'point'` per layer.

---

## 4. Live Displacement Warp (`gl/liveResolve.mjs`)

Placement modes with `displacement > 0` (such as `grid` or `noise`):
- **Deterministic Stills:** Still bakes, SNAP exports, and `renderFinal` pin the sample slice to $nt_0 = (\text{seed} \ \& \ \text{0xffff}) \times 0.02 \times \text{noiseSpeed}$, guaranteeing that offline golden placement fixture hashes remain 100% bit-identical.
- **Live Weather Offset Pass:** When running interactively, `liveResolve.mjs` applies a live displacement delta based on loop-accumulated time:
  $$nt_{\text{live}} = nt_0 + \text{loopTimeSec} \times \text{noiseSpeed}$$
- **Zero Cache Busting:** The live warp is applied as an instance offset pass in `liveResolve.mjs`, preserving the `geometrySignature` cache in `buildPlacements.js` without per-frame geometry re-allocation or hitching.
- **Domain-Warped Mode `layers`:** The 5 horizontal geological bands in mode `layers` slip at differing octave rates:
  $$\text{speed}_{\text{band}} = \text{noiseSpeed} \times (0.4 + \text{band} \times 0.25)$$

---

## 5. Channel-Isolated Deterministic PRNG (`engine/kernel/rng.js`)

All generative decisions use independent, index-stable RNG channels. Mutating one property never perturbs the stream of another:

| Channel | Identifier | Purpose |
|---|---|---|
| `CH.dens` | 0 | Density drop decisions |
| `CH.geo` | 1 | Positional coordinates and jitter |
| `CH.attr` | 2 | Scale, rotation, and alpha ranges |
| `CH.asset` | 3 | Asset selection |
| `CH.color` | 4 | Swatch pick and palette strategy assignment |
| `CH.noise` | 5 | Noise field derivation and live domain offset |
| `CH.dyn` | 6 | Particle dynamics initialization |

Each channel uses an avalanche mix (`hashU32` / `hashU01`) over the project seed, channel ID, index, and sub-seed offsets (`seedOffsets: { spatial, color, asset, noise }`).
