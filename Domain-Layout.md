# Layout, Patching & GPU Accumulation

The layout domain coordinates geometric distribution, inter-track physics patches, and GPU-accelerated accumulation buffers.

---

## 1. Multi-Track Architecture & Caps

Kinetic Curator supports up to **4 content tracks** (KC-1 through KC-4) and **4 FX adjustment tracks**:
- Each content track holds a complete instrument state: seed, sub-seed offsets, palette, layout mode, cellular automata grid, and asset weights.
- The active track is edited live in the primary store; non-active tracks are preserved in `layerSnapshots`.
- Multi-layer compositing respects per-track blend modes (`normal`, `screen`, `multiply`, `overlay`, `difference`, `plus-lighter`, `soft-light`) and opacity. A non-normal blend applies uniformly to every item in a layer (`sceneContract.js`'s `toInstance`) — the renderer coalesces that whole run into one scratch-draw + one composite rather than one GPU round-trip per item, which matters at scale: the SWARM flagship voice alone renders ~420 screen-blended items.

---

## 2. Physical Inter-Track Patching (`gl/liveResolve.mjs`)

Tracks can couple to one another through physical interaction dialects without needing a complex node-graph patch bay:

| Patch Mode | Timing | Physics & Behavior |
|---|---|---|
| **OFF** | — | Isolated track; standard stack and layer blend only. |
| **FIELD** | Same-frame | Source track items act as attraction / repulsion wells for target items ($1/(d^2 + \epsilon)$ soft-well force clamped to $\text{HOP\_MAX\_PX} = 4$). |
| **FEED** | Delay-1 | Target track samples the previous frame's source positions as a velocity/flow field. |
| **MOD** | Real-time | Source track motion metrics (speed and agitation calculated via `motionMetrics`) modulate the target's `scale` (glow), `alpha` (fade), and `x` (displace). Fully driven by both cloud swarms and HYPE organisms (Spine F). |

**Targets address by stable identity, not screen position (#457).** A patch's target used to be a raw ordinal index into the *visible-only* content array — hiding, soloing, reordering, or removing a layer silently retargeted the patch to whatever now sat at that index. Targets now resolve through the layer's own stable `id` string instead. FEED's delay buffers still need small, bounded numeric slot ids internally (one fixed-size `Float32Array` per slot), so `liveResolve.mjs` keeps a `feedSlots` adapter map (`layerId → numeric slot`, assigned once, reused, freed on true removal) bridging stable ids to that numeric ABI — MOD and FIELD don't need it and resolve targets directly by id.

---

## 3. Chip Transitions: Item-Level Morph (superseded Spine E's pixel dissolve)

Chip clicks (mode, palette, preset, voice) no longer cross-fade two rendered frames as pixels. Every particle, object, and asset stays alive through the switch and tweens its own position/scale/rotation/color toward the new layout — the "grow, don't stamp" principle applied to transitions themselves, not just to trails.

- **Why the change:** the original Spine E pixel dissolve (`mixWithHold` via the `paletteMix` state machine) looked right on paper but read as a wash-out cross-fade in practice — not the continuous flow the instrument wants. `app/src/engine/kernel/itemMorph.mjs` (pure, selfcheck'd) replaced it for every chip-triggered transition.
- **How matching works:** there's no true identity across two different placement algorithms — grid's item 5 has no real counterpart in cellular-automaton. `matchItems()` groups old and new items by `assetId`, then greedily pairs each group by nearest on-screen distance. The same shape slides to its nearest new slot within its own asset group; items unique to the old layout fade out in place, items unique to the new one fade in at their new spot.
- **Where it lives:** `liveResolve.mjs` gives each content layer a signature (mode/behave/palette/asset-set — the same fields that used to trigger the pixel dissolve). On change, the layer's last-shown items become the morph's `fromItems`, tweening toward the freshly-simulated `toItems` over the MIX duration (reusing `paletteMix.mjs`'s smootherstep easing). Runs *after* FIELD/FEED/MOD patch application, so those always see true simulated positions, never a blended in-transition frame. A second click mid-morph re-bases from whatever's actually on screen rather than snapping.
- **What the pixel dissolve still does:** `mixWithHold` isn't gone — it's scoped down to manual voice-MIX scrubbing (dragging the MIX control by hand) only. Auto chip-triggered transitions never touch it, so there's exactly one transition mechanism per trigger, never two stacked.
- **Known limit, by design:** there is no cross-generator item identity to find — if the nearest-position heuristic produces a visibly wrong pairing on some specific mode transition, that's the heuristic's honest limit, not a hidden bug.
- **Adopt-on-enter matching bug, fixed (#427):** swarm-mode transitions (e.g. GRID → MURMURATION) let fresh particles adopt an existing on-screen item's position when they share an asset, so survivors glide into the new mode instead of reflowing from scratch. The fresh items coming out of `ParticleSystem.getItems()` carried `.asset` (an object) while the matcher groups by `.assetId` (a string) — every fresh item fell into one shared `'default'` bucket and adoption silently matched nothing. Fixed by deriving `assetId` from `.asset?.id` before matching.
- **Landing-order z-fight, fixed (#444/#464):** a same-frame reorder during the landing tween could put two items at the identical depth for one frame, a visible flicker. Part of the same "one-frame reorder" bug family as #451/#457, which the KINETICS guardrail pass (see [Kinetics Glossary](Domain-Kinetics)) proposes a generic `ORDER-CONTRACT` tripwire for.

**Slider Springs & Float Counts** (Spine E, still current): parameter sliders smooth via exponential damping on the loop clock, $\Delta v = (v_{\text{target}} - v_{\text{current}}) \times (1 - e^{-14 \times \text{dtSec}})$, settling cleanly and rounding to clean integers at rest. Particle counts animate as floating-point quantities; fractional items fade their alpha continuously on spawn and death.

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

## 6. The sampler registry

Every layout mode is a registered sampler in `app/src/engine/kernel/sample/registry.js`, enumerated in `app/src/data/layout-modes.js`. The full set today:

`random` · `grid` · `fibonacci` · **`phyllotaxis`** · `radial` · `truchet` · `swarm` · `noise` (warp) · `hype` (moth·hype) · `stratified` · `flow` (wave) · `brush` · `layers` · `rails` · `ca` (cellular) · `voronoi` (vein) · `l-system` · `dla` · `eden` · `orbit` · `abacus` · `poisson` · `gaussian` · `circlepack` · **`colonize`** · **`voronoi-cells`** · `murmuration`

- **phyllotaxis** (#673) is the golden-angle family's exposed form: fibonacci is its fixed point (Vogel's disc at exactly 2π/φ²). The **DIVERGENCE** slider in BUILD (−20°…+20°, 0.1° steps) offsets the divergence angle — the only knob that changes the parastichy, the count of visible spiral arms. At 0° it's bit-identical to fibonacci; a fraction of a degree off and the eye counts a different arm family.
- **voronoi-cells** (#1196) deals marks into true Voronoi cells. Seeds are a small Poisson-disc set (~16); each mark is assigned to a cell and sampled inside it, and the `t` lane carries the normalized cell index so palette and modulation can key per cell. Its sibling `voronoi` (vein) is the older mode that carves the seams as negative space instead of filling the cells. Placement jitter is applied after the cell test.
- **colonize** (#1197) is space-colonization growth: a branching network grows from a root at the plate centre toward scattered Poisson attractors, consuming them as veins arrive. Species knobs: influence radius (90), kill radius (18), branch probability (0.25), step (7); hard caps (2,048 nodes, 1,200 steps) keep the canvas from saturating. Marks are dealt along the grown nodes; `t` carries normalized distance from the root, so motion and band colouring ride the growth order. No jitter — it would break the vein structure. This is the pursuit family (venation); `dla` / `eden` (#720) are the other family, aggregation — particles sticking to a cluster, coral-like. The families stay distinct in look and code path.
- The substrate modes `poisson` (#1193), `gaussian` (#1194) and `circlepack` (#1195) landed with the growth family; the Poisson-disc set is also the seed/attractor substrate the two modes above build on.

## 7. Field→channel: the MAP row (`engine/fieldMap.mjs`)

A MATH-stratum modulation (#1199) that lives in the layout panel's MAP row. It samples a scalar field at each mark's position, runs the sample through a response curve, and remaps an *existing* visual channel of the mark — it emits no marks of its own.

- **Fields:** `noise` (seeded fBm) or `density` (local mark density, grid-binned neighbour counts over the placed items — a pure function of the positions, so deterministic per seed exactly like them).
- **Channels:** `weight`, `saturation`, `scale`. Saturation remaps the mark's palette hexes toward the mapped saturation and composes with the palette (amount 0 is byte-identical). Weight and scale both act on the mark's footprint: KC-1 renders marks as atlas stamps and has no per-instance stroke-width attribute, so weight drives the footprint over a thickness-tuned range (×0.55–1.45; reads as stroke weight on stroked/line assets) while scale uses the wider size-contrast range (×0.4–1.9).
- **Curves:** linear, smooth (smootherstep) or stepped (4 steps) response curves exist in the config; the MAP row exposes field, channel and amount.
- **Cost:** CPU-only, evaluated inside `buildPlacements`. The gate is load-bearing: amount 0, field off or channel off leaves items untouched and skips the maths entirely. Zero GPU cost — nothing new is uploaded, the shader is untouched.
