# Layout, Patching & GPU Accumulation

The layout domain coordinates geometric distribution, inter-track physics patches, and GPU-accelerated accumulation buffers.

---

## 1. Multi-Track Architecture & Caps

Kinetic Curator supports up to **4 content tracks** (KC-1 through KC-4) and **4 FX adjustment tracks**:
- Each content track holds a complete instrument state: seed, sub-seed offsets, palette, layout mode, cellular automata grid, and asset weights.
- The active track is edited live in the primary store; non-active tracks are preserved in `layerSnapshots`.
- Multi-layer compositing respects per-track blend modes (`normal`, `screen`, `multiply`, `overlay`, `difference`, `plus-lighter`, `soft-light`) and opacity.

---

## 2. Physical Inter-Track Patching (`gl/liveResolve.mjs`)

Tracks can couple to one another through physical interaction dialects without needing a complex node-graph patch bay:

| Patch Mode | Timing | Physics & Behavior |
|---|---|---|
| **OFF** | — | Isolated track; standard stack and layer blend only. |
| **FIELD** | Same-frame | Source track items act as attraction / repulsion wells for target items ($1/(d^2 + \epsilon)$ soft-well force clamped to $\text{HOP\_MAX\_PX} = 4$). |
| **FEED** | Delay-1 | Target track samples the previous frame's source positions as a velocity/flow field. |
| **MOD** | Real-time | Source track motion metrics (speed and agitation calculated via `motionMetrics`) modulate the target's `scale` (glow), `alpha` (fade), and `x` (displace). Fully driven by both cloud swarms and HYPE organisms (Spine F). |

---

## 3. Mode Dissolves & Slider Springs (Spine E)

Gestures on the stage are smooth and instrument-like rather than abrasive cuts:
- **Pixel Dissolve for Chips:** Clicking mode chips (e.g. grid, fibonacci, swarm) or flagship voices triggers a GPU hold crossfade (`mixWithHold`) via the `paletteMix` state machine. Mode transitions dissolve seamlessly over the MIX slider or voice `blendSeconds`.
- **Loop-Clock Slider Springs:** Slider adjustments are smoothed via exponential damping on the loop clock:
  $$\Delta v = (v_{\text{target}} - v_{\text{current}}) \times \left(1 - e^{-14 \times \text{dtSec}}\right)$$
  Settles cleanly and rounds to clean integers upon gesture completion.
- **Continuous Float Counts:** Particle counts animate smoothly as floating-point quantities; fractional items fade their alpha continuously on spawn and death.

---

## 4. GPU Accumulation (ACCUM) & Optics

When ACCUM is engaged, visual trails are generated via a ping-pong framebuffer loop on the GPU:
- **Half-Resolution on Retina:** The feedback buffer runs at half resolution and is presented upscaled, reclaiming GPU headroom while keeping trails smooth and resolution-independent.
- **Velocity Smear:** Instances stretch along their velocity vectors, producing cinematic motion blur rather than strobing during high-speed leaps.
- **Optical Passes:** Halation, mip-chain bloom, stipple diffusion, chromatic edge offset, and multi-tap feedback echoes.
- **Live Gestures:** Instant FREEZE, CLEAR, and SWELL (breathing swell modulating feedback trail length).
- **True REC & Stills:** WebM screen recording captures the real composited ACCUM framebuffer.

---

## 5. Live Displacement & Geological Sediment

- **Live Displacement Pass:** When `displacement > 0`, `liveResolve.mjs` feeds loop-accumulated time into the fBm warp without busting placement geometry signatures.
- **Mode `layers` Sediment:** The 5-band horizontal sediment sampler slips at differentiated octave speeds:
  $$\text{speed}_{\text{band}} = \text{noiseSpeed} \times (0.4 + \text{band} \times 0.25)$$
  allowing bands to glide past one another like natural strata.
