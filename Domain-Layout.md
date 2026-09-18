# Layout & GPU Accumulation

The layout domain coordinates geometric placement, transform matrices, and visual trail accumulation — all on the GPU.

## GPU accumulation (ACCUM)

- A **ping-pong trail buffer** on the GPU fades the previous frame, then composites the live frame on top each tick. When ACCUM is on, the trail buffer *is* the picture.
- **Half-resolution on Retina** (#309): the feedback pair runs at half res and is presented upscaled — the trail math is resolution-independent, so this buys back GPU headroom with no visible difference. **Velocity smear** stretches the feedback along the direction of motion, so fast moves read as motion blur instead of strobing.
- **Optics:** halation (GPU kernel as the documented reference look), **mip-chain bloom + stipple diffusion + chromatic edge offset** (#317 — the glow is no longer a gaussian; it reads as light, not haze), blur-over-time, flow-advected/smoke-curled trails, multi-tap echoes, audio-reactive glow. **GLOW now spans 0–0.25** — the full slider travel is the usable range; it can't blow out anymore.
- **Gestures:** FREEZE / CLEAR / SWELL.
- **WebM REC captures trails** — recording reads the real composited pixels (#219). Stills export the trail buffer; offline true-resolution trails via `studio.py render --accum`.

## FX layers — Photoshop semantics, enforced

Every FX layer **adjusts everything below it** (#227) — true adjustment-layer semantics, not a labeled approximation. Stacked FX compose. The shipped GPU FX library (all GLSL passes): rgbSplit, displace, tear, grain, scanlines, posterize, invert, solarize, edge — chained per FX layer, each with a declared cost tier feeding the governor. (The old Blur FX entry was cut in #319 — it was already dead on the GPU; the add-menu curates 4: RGB Split, Displace, Tear, Invert. The other five stay fully renderable.)

## Multi-layer compositing

Each layer keeps its own mode/params/asset pool and composites onto the stack below with its own blend mode and opacity; switching the active layer swaps a snapshot in and out of the shared live fields rather than duplicating state per layer.

## Honest blur

WebGL blur is **multipass** (up to 4 H/V pairs) with a real ceiling. Radius 0 is provably a true no-op; the slider clamps past the ceiling instead of promising what the shader can't deliver.
