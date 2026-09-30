# Plenum Engine

The render engine's name. Every frame begins as void; the engine fills nothing with picture.

## The principle

The simulation is the negative; the frame is the print. Between them, every pass earns its place. Dither is the final thing that touches pixels — after grain, after everything. The void is where every frame begins; the plenum is where it arrives, 60 times a second, and the nothing never shows.

## The five phases, in order

1. **Sweep** — dead-code removal. The pipes get cleaned before new water flows: placement, color, and motion-energy dead code removed before earning anything back.
2. **Resolve** — exposure → ACES-approx tonemap → FXAA 3.11 edge AA → Bayer dither (1/255) in the final pass. Highlights roll off like film instead of clipping; edges get one cheap AA pass; gradients grain instead of posterizing. Each stage is gated (`u_aces` / `u_fxaa` / `u_dither`) — all off is a pixel-identical clamp bypass, so goldens never move. Dither stays the last thing that touches pixels. FXAA is opt-in and the governor's first shed (cut 0). The fidelity floor everything else stands on.
3. **Hold** — atlas stability. The MIX never rebakes visibly mid-blend: atlas-affecting keys step, and the loop keeps drawing on existing combos while new ones bake. No jitter, no held frames.
4. **Finish** — a fixed finishing chain per FX layer, grain-family locked to the final step. Grain goes over the finished frame, never under it.
5. **Light** — chiaroscuro: one sun + bevel normals. Light models the finished picture; speculars arrive already under the tonemap's care.

The full record is [`docs/PLENUM.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/PLENUM.md).
