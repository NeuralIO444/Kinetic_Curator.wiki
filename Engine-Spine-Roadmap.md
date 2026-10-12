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
| **E** | **Mode Dissolve + Slider Springs** | **Shipped, then superseded** | Slider springs and float particle counts are still current. The pixel-dissolve half (`paletteMix`/`mixWithHold` for chip transitions) was replaced post-ship by item-level morph — see [Layout & Accumulation §3](Domain-Layout). `mixWithHold` now backs only manual voice-MIX scrubbing. |
| **F** | **One Weather (Shared Noise + Curl Wind)** | **Shipped** | Single resolver-owned `createNoise(projectSeed)`; domain offsets per track; divergence-free `curl2` wind default; live displacement offset pass; organism `vx`/`vy` driving MOD. |
| **G** | **Buffer Hygiene & Instancing** | **Shipped (partial)** | `drawInstances` reuses a capped, grown-on-demand VBO via `bufferSubData` instead of reallocating on every draw call. Consecutive same-blend isolated items coalesce into one scratch-draw + composite instead of one per item (found necessary, not optional — see note below). Not done: folding across *interleaved* different-blend runs, deferred as genuinely order-sensitive. |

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
  - ~~Mode switches ride the `paletteMix` GPU framebuffer hold, crossfading between geometries seamlessly over the MIX duration.~~ **Superseded** — this read as a wash-out cross-fade rather than continuous flow in practice. Replaced by item-level morph (`engine/kernel/itemMorph.mjs`): every particle tweens its own position/scale/color toward the new layout instead of two frames dissolving. Full writeup: [Layout & Accumulation §3](Domain-Layout).
  - Parameter sliders feature exponential damping springs on the loop clock with clean integer rounding at rest.
  - Particle count supports floating-point quantities, smoothly fading the fractional agent's alpha during spawn and death.

### Spine F — One Weather: Shared Noise, Curl Wind & Organism MOD
- **Problem:** Different tracks minted disconnected noise worlds, flock trails collapsed into compression sinks, live displacement was frozen to a seed slice, and HYPE organism tracks were inert when patched to MOD.
- **Solution:**
  - The live resolver owns a single `worldNoise` instance from `projectSeed`; tracks share the climate through domain offsets (`seedOffsets.noise`).
  - Swarm physics defaults flock, murmuration, and mold to divergence-free `noise.curl2(...)` wind forces.
  - Live displacement updates as a non-destructive runtime offset pass using `loopTimeMs`, domain-warping the 5 bands of mode `layers`.
  - Organism items emit real `vx` and `vy`, enabling HYPE tracks to actively modulate target tracks via the MOD patch.

---

## 3. Post-ship findings & fixes

Spines C–F landed as direct pushes to `main` rather than through the per-letter PR + review gate `AGENTS.md` describes — reviewed only afterward, in one batch ([Spines C–F Review](Engine-Spines-C-F-Review)). That batch review caught real regressions, since fixed:

- **Isolated-item blend regression.** `renderLayerInstances`' per-item non-normal-blend path looked up the atlas cell by the old `asset|tint|accent` combo key. Spine D re-keyed the live atlas to asset-id only, with no fallback on this specific path (the normal-blend batch path had one). Every layer item on a non-normal blend mode — screen, multiply, etc. — silently never rendered live, while stills export (still keyed by the full combo) was unaffected. The SWARM flagship voice sets `blendMode: 'screen'` uniformly across all ~420 of its items, so this wasn't an edge case: SWARM was invisible on the live canvas.
- **The fix exposed a real performance cliff.** Once the ~420 screen-blended SWARM items started rendering correctly, each one went through the isolated-item path's full scratch-FBO clear/draw/composite/copy cycle — fast enough on a real GPU to hide, but enough sequential GL round-trips to blow well past CI's e2e timeout on a slower, software-rendered runner (3/3 identical CI failures on the same test, reproduced 0/5 times locally with a fresh production build — the discrepancy was real GPU vs. CI's software rasterizer, not flakiness). Fixed by coalescing a *consecutive run* of same-blend isolated items into one scratch-draw + one composite — safe because a run shares one blend value by construction (nothing of a different blend sits between them in stacking order to reorder past), and because the scene contract assigns exactly one `blendMode` per layer today, so a "run" is typically a layer's entire isolated set. This is Spine G's "fold" bullet, done because it turned out load-bearing, not optional.
- **CI itself was broken before any of this.** A leftover `let useCurl = false;` from Spine F's wind-mode branch (every code path reassigns it before it's ever read) tripped ESLint's `no-useless-assignment` rule — `main`'s `lint-build-selfcheck` job had been red since Spine F landed. Fixed, unblocking clean CI for every PR after it.

### The layer-focus-swap discontinuity family

`layersSlice.setActiveLayer` spreads the newly-selected layer's snapshot into the shared top-level `seed`/`layoutParams`/`paletteId` fields — by design, only the *active* layer's editing surface lives there; other layers render from their own `layerSnapshots`. Selecting a layer to edit its blend/opacity is a pure UI-focus change with no visual effect on the composite — but several pieces of loop state couldn't tell that apart from an actual edit, each producing its own visible "jump" on selection. Found and fixed one at a time, across four PRs:

1. **The mode/palette dissolve fired.** `paletteMix`'s change detector reads the same shared fields Spine E's dissolve machinery watches — a focus swap looked identical to a real mode/palette change. Fixed with `paletteMix.resync()`: on an active-layer swap, the detector silently re-baselines to the new layer's values instead of reading them as a change.
2. **The slider-spring cache held the wrong layer's numbers.** `liveLoop.mjs`'s loop-clock spring smoothing (`smoothedLayoutParams`) kept the *previous* layer's values across a swap — every numeric param (scale, alpha, audio depths, life drift) would visibly spring from the old layer's settled value toward the new layer's, instead of starting there. Fixed by clearing the cache on the same swap `paletteMix.resync()` already detects.
3. **Life drift and world noise weren't per-layer.** The 12.5Hz life LFO (`driftOverlay`) was spread over the *active* layer only, so a focus swap hopped it: the outgoing layer snapped to raw values (displacement/jitter/noiseSpeed all jumping), the incoming layer started drifting mid-stream, and `useContinuousLife`'s baseline re-anchored on the same tick — three discontinuities compounding as "a very subtle jump" nobody could pin down at first. Fixed by making `applyLifeDrift()` a pure per-layer function in `liveResolve.mjs` — each layer's own params + lifeDrift + locks + the shared loop clock, swap-invariant by construction.
4. **A dead pathway was still running.** Spine C moved life ownership into `liveLoop.mjs`, which writes the full life object every frame — but `useCanvasLife` kept writing its own `lifeRef.current` at ~6Hz to a value nothing read anymore (the loop's own `lifeRef?.current || {}` read had already been removed). Two writers, zero readers, re-rendering `CanvasPanel` every 160ms for nothing. Deleted the whole pathway rather than fix a race no one would ever observe.

The pattern worth remembering: when per-track state is exposed by swapping which layer's data occupies a shared "active" slot, *every* piece of derived/smoothed/cached state downstream of that slot needs to either be keyed per-layer or explicitly re-baselined on the swap — a focus change is easy to mistake for an edit in exactly the number of places this had to be fixed in.

---

## 4. Second wave: the KINETICS design pass (2026-09-22/23)

With Spines A–F closed and reviewed, a design pass introduced a six-noun vocabulary — CLOCK, LIFE, DYNAMICS, FIELDS, TRACKS, TRANSITIONS — for talking about the live loop precisely instead of by spine letter. See [Kinetics Glossary](Domain-Kinetics) for the full taxonomy. The pass itself surfaced a batch of real bugs (issues #450–#458), fixed the same day, plus a few adjacent fixes landed in the same window:

- **#427 — Adopt-on-enter matched nothing.** Swarm-mode transitions (e.g. GRID → MURMURATION) were supposed to let fresh particles adopt an existing on-screen item's position when it shared an asset, so members that survive a mode switch glide rather than reflow from scratch. `ParticleSystem.getItems()`'s fresh items carry `.asset` (an object), but the matcher groups by `.assetId` (a string) — every fresh item fell into one shared `'default'` bucket and nothing ever matched. Fixed by mapping `.asset?.id` onto `.assetId` before matching.
- **#457 — PATCH targets addressed layers by screen position, not identity.** MOD/FIELD/FEED patch targets were a raw ordinal index into the *visible-only* content array. Hiding, soloing, reordering, or removing a layer silently retargeted the patch to whatever now sat at that index. Fixed by resolving the target through the layer's own stable `id` string; FEED's fixed-size per-slot delay buffers still need small bounded numeric ids, so a `feedSlots` adapter map (`layerId → numeric slot`, assigned once, freed on removal) bridges stable ids to the old numeric ABI.
- **#450 — warpPhase reset on a mere hide.** The live-displacement phase accumulator was pruned whenever a layer left the *visible* set, so hiding and re-showing a layer snapped its warp phase back to zero instead of continuing from where it left off. Fixed by pruning warpPhase against a broader "every layer in the document, visible or not" set instead of the visible-only alive set.
- **#460 — warpPhase could walk backward.** The accumulator's `lastMs` high-water mark was a raw assignment (`wp.lastMs = nowMs`), so a backward jump in `loopTimeMs` (e.g. resuming from a clamped dip) could walk it down and over-credit elapsed time on the next tick. Fixed to a true monotonic high-water mark: `wp.lastMs = Math.max(wp.lastMs, nowMs)`.
- **#452 — `captureFrame()` mutated state just by peeking.** Still-export capture rebuilt the frame by calling the same per-frame builder real playback uses, which meant every capture also advanced breath springs, slider-ease smoothing, and audio ballistics by one uncounted step. Every one of those accumulators is proportional to `dtSec`, so passing `dtSec=0` is an exact no-op identity update — `captureFrame()` now peeks at `loopTimeMs` with `dtSec=0` instead of stepping physics forward.
- **#454 — a non-finite pointer attractor could crash the swarm.** A zero-size canvas rect (hidden tab, mid-layout) produced `Infinity`/`NaN` when computing the pointer attractor; feeding that into the spatial hash threw `RangeError: Invalid typed array length`. Fixed with a size guard in `useCanvasViewport.js` and a `Number.isFinite` backstop directly around the attraction-force block in `particles.js`.
- **#458 — METRO phrase ticks ignored the shed/pause state.** `usePhraseLoop.js`'s METRO effect could keep ticking the phrase clock while `slowRender` or `batchPaused` was active, drifting the beat away from what was actually rendering. Fixed by folding both flags into the effect's guard; the gating logic was pulled out as an exported pure function (`metroTickGated`) so it's unit-testable without a React renderer, matching `beatArbiter.js`'s `routeBeat` pattern.
- **Guardrail tiers, decided (Matt, 2026-09-23):** Tier A (assertions/selfchecks — already the norm), Tier B (runtime tripwires through the existing `renderFault`/diagnosticsLog infra), and a proposed Tier C generic `ORDER-CONTRACT` tripwire in `buildSceneContract` aimed at the whole "one-frame reorder" bug class #444/#451/#457 all share.
- **Also landed nearby, same window:** #444 (chip-morph landing z-fight, fixed as #464), plus #453/#465/#469/#420/#431 from a concurrent work session (including the `paletteMix.mjs` rename from `mixEase` → `morphEase` referenced above).

The issues this pass opened are all closed now: **#456** (TRACKS patches dropped on save/load + the 4-track cap bypassable on load), **#451** (the second DYNAMICS-driven z-fight generator), **#474** (a slowRender-specific warp pop), and **#478** (the `cache-verify.spec.js` CI flake). The guardrail tiers below are the standing decisions.

---

## 5. After the spines: the petri-dish phases (2026-10)

With the spines closed, work is ordered by the petri-dish roadmap (`docs/ROADMAP_PETRI_DISH.md` in the repo): one phase open at a time, desktop and iPad first, live stage use welcome but not the design driver. Status as of the 2026-10-12 sync:

| Phase | Focus | Status |
|---|---|---|
| **1** | **The dish spine** — the live loop and the replayer step one dish; strata replace the mixer | **Done** |
| **2** | **Stress, bands, telemetry** — honest signals drive band changes; takes record their stress + band history | **Done** |
| **3** | **Wet lab & hierarchy** — the asset panel as bio wet lab; pins, attachment, creatures form under pressure + field conditions | **Open** — steps 1–3 built (hierarchy core, PIN tool, ATTACH points + dish pressure, the formation rule); step 4, the Moth Pilot (#1206), in progress; step 5 next |
| **4** | **Influences** — Davis, LOIS and the Queen read the band and the room (#1356) | Named, not open yet |

**The dish roster is the BUILD panel now.** Phase 1's strata rebuild (#1203) shipped the block-stack panel: chunky strata blocks ordered ▲ FRONT → GROUND ▼ ("stack order is depth"), each with a left type stripe (CONTENT teal, MATH red, FX purple), a position numeral, movement/state controls, and a one-line amber parameter summary when collapsed; tapping expands the block inline to the same editors the old rows had. Along the left edge between two blocks, the stripe splits into a **mix seam** — two thin lines, one per neighbour's type colour, crossfading between different types and running unbroken between same-type neighbours. **+ ADD STRATUM** sits at the bottom (one-tap add; long-press opens the type chooser). The roster data model is unchanged — this is a pure UI restructure — and reorder still trades within a type.

**One-dish ground effects (#1183)** — the four slices are built, each per content stratum and off at 0: **GROUND** (marks lean toward the pattern tile beneath them), **EDGE** (tile-edge nudge — marks ease off tile edges), **SHADOW** (soft contact shadow — marks rest on the ground beneath them), **SNAP** (palette snap — marks take the exact colours of the tile beneath them). Stills equal live. #1183 stays open as the umbrella for the rest of the one-dish vision (FX as weather, MATH as forces/tone, the rift) — those get their own slices when ordered.

**Telemetry (Phase 2's signal surface)** — the activity feed's gap closure (G1–G15) landed 2026-10-12: epoch `keptAt` stamps on favorites, a 5-second activity heartbeat while the artist is active, and the per-signal instruments the voice records read. Full detail: [Telemetry & the Honest Feed](Telemetry-Honest-Feed).

**Design records, not features.** The trio research set (`docs/research/` in the repo, 2026-10-12) — kc-voice/1 voice records (LOIS / Davis / the Queen, 16 states each), the governor channel, the producer-director-editor loop, DLC discovery — is design documentation. The governor channel and the 16-state surfaces are **not built**; the wiki points at the records so the designs are findable, and documents only what the code does.

**Platform notes:** the iPad WebView worker verification (#1312) is still open; the WebGPU path (#1298) stays deferred until the transform-feedback path is proven. Open-issue count at this sync: 17.
