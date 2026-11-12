<div align="center">

# ◈ Kinetic Curator

**A generative art instrument for live visual performance — one machine, on the GPU.**
React 19 + Vite + WebGL2. Curate the parameters, let the seed drive the chaos.

[![CI](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/ci.yml/badge.svg)](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/ci.yml)
[![Deploy](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/NeuralIO444/Kinetic_Curator/actions/workflows/deploy-pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/LICENSE)
![Version](https://img.shields.io/badge/version-0.9.0-orange)

**[▶ Live Demo](https://neuralio444.github.io/Kinetic_Curator/)** · [Changelog](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/CHANGELOG.md) · [Open an Issue](https://github.com/NeuralIO444/Kinetic_Curator/issues/new)

</div>

---

## What is this?

Inspired by the working method of Joshua Davis and the generative algorithms of the demoscene — **"curated chaos."** You set the parameters (layout, assets, palette); a deterministic seed drives the rest. Live audio, bio-drives, and an autonomous Evolve engine keep it moving without ever losing reproducibility — the full project JSON is the reproducible unit.

The central thesis: **the governor is the curator.** Not a safety valve — a taste. When resources run short it decides what survives, guided by two opposing forces: the Teenage Engineering enforcer ("what can we afford?") and the Davis curator ("what's worth keeping?"). The tension between them is the product. Read the full story in [The Idea](Philosophy-Manifesto).

---

## The instrument at a glance

- **One WebGL2 renderer** — the live canvas runs the real GPU pipeline, so what you play is what renders. The old SVG live canvas is gone. 60 FPS is the bar.
- **Engine Spine Architecture** — disciplined core loop improvements spanning invariant `dt` clocks, seamless atlas presentation during bakes, critically damped heading springs, live GPU mask tinting, and single-world divergence-free curl wind. Spines A–F are merged and closed; several post-ship regressions were found and fixed, including a real GPU perf cliff. (See [Engine Spine Roadmap](Engine-Spine-Roadmap)).
- **Physical Patch Dialects (FIELD / FEED / MOD)** — content layers interact physically: same-frame particle attraction wells (FIELD), delay-1 flow field sampling (FEED), and real-time motion metrics driving target glow, fade, and displacement (MOD).
- **FX strata** — adjustment strata in the Photoshop sense: each one affects everything below it, and stacked FX compose honestly (up to 4 FX tracks). One FX family per track, so a track reads as a single effect unit. (#732)
- **ACCUM trails** — GPU accumulation at half-res on Retina with velocity smear; halation, mip-bloom, stipple diffusion, chromatic edge offset; flow-advected/smoke-curled trails and multi-tap echoes; audio-reactive glow; silence is a true no-op.
- **The WET engine, finished** — a wet-frame service owns the field now: a 128-grid simulation, two-compartment pigment with Kubelka-Munk mixing, edge darkening as the drying signature, footprint stamps, strata that soak where the field is wet, and stills that carry the field by warm-up rehearsal. (#1809–#1815)
- **The Book** — design-history chapters deal the show: the Marks pool, rounds judged by LOIS, a CURATOR that narrows inside its chapter, and a book that learns — chapter memory, the Queen's lean, LOIS's grudge. (#1853–#1858)
- **FIELD — a second field, of type** — four locked poets as baked stamp decks, dealt by the Book shuffle; the poem is formed by the stage's own letters, genre-gated, silent by default. (See [FIELD — Poetic Type System](FIELD-Poetic-Type-System)) (#1901)
- **Asset descriptors** — measured traits, role fits, and faceted tags on every asset; a pool inspector to edit them; kits that deal a seeded share from three named sets; Davis dealing creature parts by role fit. (#1941)
- **Item-Level Chip Morph** — mode, palette, preset, and voice chips no longer cross-fade two rendered frames as pixels. Every particle stays alive through the switch and tweens its own position/scale/color toward the new layout; a nearest-same-asset heuristic pairs old items to new ones since there's no true identity across two placement algorithms. The GPU pixel dissolve still exists, scoped down to manual voice-MIX scrubbing only. Sliders feature exponential loop-clock damping springs.
- **Plenum Engine** — the render engine has a name and a five-phase order: sweep, resolve, hold, finish, light. Every frame begins as void; the plenum is where it arrives, 60 times a second. (See [Plenum Engine](Plenum-Engine))
- **FXAA edge AA in the resolve pass** — FXAA 3.11 runs between the ACES tonemap and the dither, opt-in per renderer, default bypass (pixel-identical when off). The governor treats it as cut 0: first to shed, last to restore. (#740)
- **Grain & dither hardening** — grain stays premultiplied (no speckle on transparent pixels), dither amplitude fixed at 1/255. (#744, #748, #532)
- **Living boot / First Light** — the instrument wakes up playing, never blank. A curated starter preset, palette, and 2–3 assets are rolled on boot — randomness picks *which* tasteful setup, never the contents. (See [First Light](First-Light))
- **Color modes on the palette bar** — FADE (the whole picture melts), WASH (color soaks outward from the middle), INJECT (the field dyes first, the swarm catches up). One shared 0–8s MIX slider sets the time. (See [Color Modes](Color-Modes))
- **New sampler: phyllotaxis** — the golden-angle family with the divergence exposed. A DIVERGENCE slider (−20°…+20°) in BUILD walks the spiral-arm count off the Fibonacci fixed point. (See [Layout & Accumulation](Domain-Layout))
- **New BEHAVE mode: lorenz** — seven steering profiles now: cruise, flock, orbit, scatter, mold, levy, lorenz.
- **Pipeline SETUP + STAGE** — canvas presets (VJ and social sizes), W×H lock/swap, capture fps. The live raster *and* the scene follow the authored size: a new aspect reveals more or less canvas and never stretches the content (the 1000×700 instrument default is unchanged). STAGE: preview / fullscreen (Tauri stage window when native) / Syphon (honest not-linked status). (#606–#608)
- **Audio as data** — a METER with seven named bands, an editable modulation MATRIX (band → target → depth, ≤16 routes, saved with the project and undoable), FEEL presets (Gentle / Punchy / Violent), and a FILE source with a `kc-audio-envelope/1` sidecar for deterministic reactivity. (#790, #613, #615, #618) (See [Audio & Director](Domain-Audio-and-Davis))
- **The one CHIAROSCURO sun** — a scene-level light with per-instance diffuse, bevel-from-alpha normals, and squash-and-stretch so moving marks keep their mass; DARK GLASS voice; gate weave. (#594, #704, #741)
- **Kinemes** — whole-mark motion (spin / rock / pulse / blink / bob) assigned per asset and evaluated in the vertex shader — no asset or atlas changes. (#781)
- **Strata BUILD panel** — the roster is a block stack now: chunky strata blocks reading ▲ FRONT → GROUND ▼ (stack order is depth), each with a type stripe (CONTENT teal / MATH red / FX purple), a position numeral, and a one-line amber parameter summary when collapsed; tap to expand inline. Between blocks the stripe splits into a **mix seam** — two thin lines, one per neighbour's colour, crossfading across types. **+ ADD STRATUM** at the bottom: one-tap add, long-press for the type chooser. (#1203)
- **Growth & cellular layouts** — two new sampler families: **voronoi cells** (marks dealt into true nearest-seed cells, `t` keying per cell) and **colonize** (space-colonization veins growing from a centre root toward scattered attractors), beside the older vein voronoi and the DLA/Eden aggregation family. Plus **heroes + attractors**: a dish-level attractor field that pools placement density, and a hard-capped handful of hero marks that break the field rules. (#1196, #1197, #1200)
- **Rhythm kinemes + field→channel** — ORGANIC (Perlin) and CADENCE (sine) kineme patterns modulate spacing, scale and rotation as a static per-seed placement layer. The MAP row maps a field (noise or local density) onto a visual channel (weight / saturation / scale) through a response curve — a MATH modulation that remaps marks and emits none. (#1198, #1199)
- **One dish, four ground effects** — marks now live in the dish's world: **GROUND** (lean toward the tile beneath), **EDGE** (ease off tile edges), **SHADOW** (soft contact shadow), **SNAP** (take the tile's exact colours). Each per stratum, off at 0, stills equal live. (#1183)
- **The honest feed, completed** — the activity feed's fifteen-signal gap closure landed: epoch `keptAt` stamps, a 5-second heartbeat while the artist is active, rolls-per-keep, undo bursts, MIDI presence (presence only), session cadence, keep trend, pass clusters, bloom returns. Measurements only — the directors still render no state the feed can't back. (See [Telemetry & the Honest Feed](Telemetry-Honest-Feed)) (#1390, #1391)
- **Per-node uniqueness** — no two nodes in lockstep: seeded per-agent phase, drift/speed multipliers and noise seed; legacy seeds stay bit-identical. Plus diorama parallax on zTiers. (#558, #796)
- **Taste curator** — import a Studio `taste.json`; CURATE picks with its head. The head now comes in two kinds: the linear head, and a **tree head** — an XGBoost ensemble distilled on the Studio and printed as plain trees in the same file. The dice are ordered within their family strata by score, Davis cites the splits behind a pick, and a census readout reports how far the head and the room agree. (See [Taste & the Dice](Taste-and-the-Dice)) (#762, #1579–#1581)
- **Materials** — five mark bodies render in GL: flat, glass (translucent), plate (radial ink body), wash, stipple. The vocabulary is complete. (#1547–#1549)
- **Look Explorer** — the instrument mines its own unvisited territory: coverage and parameter censuses as standing instruments, a stratified miner, the mined tray in DIRECTORS, persona prospecting corners with LOIS judging real renders, and a Davis variants offspring engine. The dice feeding it were repaired — starved families get their own casts, and the write path has one ranges source of truth. (#1504–#1508, #1530, #1546, #1550)
- **Loot folder** — a local folder is a library: pick or create one in the app and KC-1 scans it. SVGs join the asset pool, palette files join the palette library, audio joins the sources. Missing files are said out loud, never silently dropped. (See [Loot Folder](Loot-Folder)) (#1479)
- **Spectral path** — bands modulate, spectrum structures: an analysis core, a live readout in STIMULI, and marks that listen to spectral features. Trio audio direction, stage 1: LOIS's keep-rate moves how soon she calls a show flat — and the trio has since grown live spectrum judgement of its own (see What's new). (#1482, #1483)
- **Synthetic Biology & Bio-Drives** — organisms feature metabolism, fatigue, hunger-boosted cohesion, chemotaxis across a $64 \times 36$ dynamic scent field, grazer traits, and radial wing fans.
- **Davis engine** — beat arbiter (phrase / evolve / both), phrase loops, Evolve sets, morph transitions, phrase clock, continuous LFO life.
- **Colour authoring** — full palette reveal, slot edit / locks, harmony schemes, user palette library.
- **Capture & Export** — SNAP, RENDER FINAL (UNCAPPED), BATCH ×N, WebM REC (with ACCUM trails), project import/export, print desk on GPU readback.
- **Tape Pre-Flight & Hardening** — strict 4-content / 4-FX track caps; pre-flight evaluation refuses arming tracks if GPU load is >= 100% of the 60 Hz budget (`TAPE FULL`).
- **Over 80 Headless Selfchecks** — comprehensive regression testing across placement goldens, RNG channel isolation, WASM simulation parity, diff policies, and spine-specific assertions.
- **Tabs, settled.** CANVAS (the live stage) + six secondary tabs: BUILD (layout modes, params, strata stack) + ASSETS (pool + Studio) + STIMULI (audio-reactive) + Director (Evolve engine, formerly DAVIS) + PLAY (performance surface: Evolve chips, beat router, MORPH EVOLVE, PHRASE LOOP) + PIPELINE (capture, batch, stage output — the old OUTPUT refactored, #542). A dev-only DEV tab holds Shader Lab, X-Ray, and Gov Tune (#692). The #248 consolidation is settled (Matt, 2026-10-05): the six-tab shape is the accepted end state. See [Architecture](Architecture-Composition-Root).

---

## What's new — synced 2026-11-11

Since the 2026-11-04 sync (99 commits on main):

- **Strata, rebuilt** — the stack is a fixed form again, in a new shape: PATTERNS/GLYPHS pinned to the bottom and locked, exactly **one** CONTENT layer, then FX, then MATH; FX stipple is real; every stratum carries a rotation (0/15/45/90). The two-content Strata Q shape is superseded. (#2038)
- **The Canon** — one style record declared once, read by Looks, Voices, taste and the Nash Book; layouts, flocking and animation as Canon records; art-history baselines as native records — op art, Warhol, Joshua Davis, The Designers Republic, and measured baselines for the seven Look-group styles; Canon records ride the core buses so the trio sees the system through them. (#2044–#2049, #2060)
- **RAY GUN** — the type-treatment expansion: treatment bus records, baked worn letters (TORN & XEROXED), the Ashworth mode (SWISS GRIT), a shared per-instance distortion channel (shear / melt / tear), POEM ↔ LIFE — an armed poem is terrain — and the CARSON / ASHWORTH doctrines. (#2010)
- **FIELD, complete** — S5, the whisper register, draws the same placed field quiet (#1906); and the review loop (#2006) judges what landed: LOIS and Davis read the plate, and the ladder can shrink, shift, re-deal or cut it.
- **DISH LIFE** — a Game-of-Life culture phase over the dish: a persistent invisible culture coupling into SCALE, FIELD glyph breathing, the pattern modes and CONTENT backgrounds, re-seeding itself from the stage under the governor's eye. (#1923)
- **Ferrofluid, reworked** — the system is invisible: asset shapes attach to the field and *are* the fluid on stage. No rendered floor. (#2039) **Riso** joins as a pickable Look — a generative icon grammar under the overprint finish, the PATTERNS layer reading as paper texture. (#2008)
- **WetLab, grown + KINETIC births** — the Big Lab (drawer window, icon rail, centered stage), a Genome Timeline (inspect, mutate, replace in place), a Lineage Tree, the Strand Bank as the assembler's working surface, and Simulate / Cultivate dry-runs (#2034, #1870–#1872, #2030). And a KINETIC press can now breed from what's on stage — ~1 in 8 with 3+ parents, cultivate gating the birth, the child banking only with its take (#2037). ACCUM's trail drive was ruled: fresh light **attracts** (#1838).
- **MegaMind, complete** — the local-model line is fully shipped: S1 the Ollama link, S2 the persona wiring over kc-voice/1, S3 LOIS judging renders and describing the stage, semantic embeddings (search + the miner's novelty axis), and replay recaps told from the take's own log. Full story: [MegaMind](MegaMind). (#1525–#1529) The Mind lane beneath it closed on device proof — Apple Intelligence conducts (#2068), the mic can ask (#2072), one ask in flight per persona (#1747). Two corrections to the 2026-10-27 note below: MegaMind is no longer parked, and #1635 closed on session evidence (Relax 0.28, Tighten 0.52).
- **Dev mode toggle** — the DEV panel (eleven tabs now, MEGAMIND among them) is reachable in release builds behind a Settings toggle: off by default, saved on the machine only, never in a project. (#2077)
- **Motion Core, begun** — one API for kineme, creatures and beasts: P0 the motion map, P1 the contract (pose deltas, motion sources, registry, time bases), P3 table-driven kineme drivers. P2 and P4–P7 remain. (#2109)
- **Trio + Director hardening** — a day's worth of small honest fixes: the intensity latch, expiring beat confidence, ownership that never lapses, a clock restart that strands nothing, ACCUM resetting on a new Look, and a cell cap for kc-neighbor's grid. (#2089–#2103, #2099)

Still honestly not done: MegaMind's device acceptance session (Matt's, on the Studio) is the only thing between #1525–#1527 and closed; the STIMULI tuning pass (#2069) is held on Matt's verdict behind its reach diagnosis (#2075); the embeddings cache policy (#2086) waits on his ruling; Syphon still shows its honest not-linked state.

---

## What's new — synced 2026-10-27

Since the 2026-10-15 sync (~107 commits on main):

- **Creatures, complete** — one seeded mirrored skeleton draws all four types (the moth, robots, L-system growths, the glitch), with Wet Lab H/L markers, a dish body, limbs grown by dish pressure, band material reaction, and ALife running underneath (bounds, dot-product facing, genome / drives / dreaming). Full story: [Creatures](Creatures). (#1634, #1657–#1662, #1688–#1691, #1694, #1723, PR #1757)
- **The ROOM is real** — the codec that sat in the design docs is shipped: face windows over a bus transcript, generative dither faces, a story machine, and an offline-curated lore bank. Full story: [The Room](The-Room). (#1560; PRs #1727–#1730)
- **KINETIC variety** — 64 looks × 64 voices, roll pools dealt from the whole library, and a tap that sweeps look → voice → the curator's capped nudge. The START pill tap-cycles the ceiling OFF → WEAK → MED → KOZ, with the honest deck readout beside it (49 assets / 33 looks / 19 voices at OFF; 294 library assets at WEAK; 64 + 64 at MED and KOZ). Warm taps no longer re-roll accumulation blur. (#1766; PR #1778, #1768)
- **Mind trio, first live stages** — a spectrum summary in the show block (centroid, flux, flatness); LOIS judges the spectrum — a held or noise-wall spectrum reads flat, a moving one rides; the trio wakes on the next bar and stops when the audio goes off. MegaMind remains parked. (#1483; PRs #1783–#1785)
- **Travel kinemes** — a FLOW transport core with leashes, PATH transports with per-stratum leashes, SURGE and parallax drift; the Queen stamps the trigger. (#1574–#1576, #1712–#1714)
- **WEATHER dial, slice 1** — the per-content-layer dial drinks the haze of the nearest FX layer above it. (#1183; PR #1703)
- **Three reads, a warp, a rewind** — the scale-band meter, mark-born weather, and the duel (#1627; PR #1717); STIMULI warps the previous frame with the music (#1490; PR #1722); retroactive capture saves the last few minutes after something good happens (#1367; PR #1696).
- **Nothing is ever silently lost** — shelf persistence, taste labels, loot index, bounded logs, catch-alls; nine surfaces speak. (#1641–#1646; PRs #1697–#1702)
- **Determinism + harness** — `Math.random` defaults dropped from the live path behind an ESLint determinism wall (PRs #1663–#1681); a CI replay gate replays a recorded take and hash-compares it in selfcheck (#1638; PR #1693); takes record their spectrum (#1534; PR #1692); device budgets judge desktop + iPad frames from the harness (#1639; PR #1695).
- **MIDI learn** — arm a row, touch a pad or knob, bound; setup is a popup modal with a bank layer and an on-screen key legend; note/CC binds. Only the iPad BLE-MIDI path remains on #617. (PRs #1721, #1724, #1726, #1749)
- **Housekeeping that shows** — Prettier is now the repo-wide format standard (PRs #1755–#1779), and the Tauri desktop shell took CSP hardening and fs-scope fixes (#1707; PRs #1782, #1752).

Still honestly not done: the governor cost head is merged and inert (no trained model, no caller); MegaMind is designed and deferred; Syphon output shows its honest not-linked state; #1635's final phase (five real sessions + the 0.28 / 0.72 band-edge verdict) is still open — its evidence tooling landed in #1758.

---

## Explore the docs

| | |
|---|---|
| 💡 **[The Idea](Philosophy-Manifesto)** | The manifesto, the two adversarial dynamics, the taste system, the feature gate |
| 🏛️ **[Architecture](Architecture-Composition-Root)** | Composition root & panel registry, state/store slices, the governor-as-curator |
| 🍏 **[KC-1 Native Architecture](KC1-Apple-Silicon-Native-Architecture)** | Apple Silicon UMA, Metal compute kernels, ANE Core ML offload, Media Engine |
| 🚀 **[Building & Running](Building-and-Running-Web-and-Desktop)** | Complete build guide for Web (GitHub Pages) and macOS Desktop (Tauri .app/.dmg) |
| 🛡️ **[Live Hardening & Tape](Architecture-Live-Hardening)** | Tape pre-flight checks, 4-track caps, present-during-bake, load shedding ladder |
| ⚡ **[Engine Spine Roadmap](Engine-Spine-Roadmap)** | The sequential spine roadmap (Spines A through F shipped) |
| ⚙️ **[Engine & Kernel](Kernel-v1-Specification)** | Deterministic placement math, staged eval pipeline, SoA buffers, WASM fast path |
| 🌪️ **[RNG & Noise Modules](Engine-RNG-and-Noise)** | 3D Simplex, fBm, divergence-free curl wind, shared world noise, channel PRNG |
| 🎨 **[Layout & Accumulation](Domain-Layout)** | GPU accumulation & compositing, physical patches (FIELD/FEED/MOD), mode dissolves |
| 🧭 **[Kinetics Glossary](Domain-Kinetics)** | CLOCK / LIFE / DYNAMICS / FIELDS / TRACKS / TRANSITIONS — the six-noun vocabulary for the loop |
| 🎵 **[Audio & Davis Engine](Domain-Audio-and-Davis)** | Audio ballistics follower, heading springs, layered life, bio-drives |
| 📡 **[Telemetry & the Honest Feed](Telemetry-Honest-Feed)** | The activity feed: every signal the directors are allowed to read, G1–G15 |
| 🧪 **[Testing & CI](Testing-and-CI)** | 80+ headless selfchecks, golden placement fixtures, WebGL diff harness |
| 📚 **[Tutorials](Tutorials-Overview)** | Four persona-driven walkthrough tracks — Davis homage, creative technologist, live VJ, open-source dev |
| 🔳 **[Plenum Engine](Plenum-Engine)** | The render engine: sweep / resolve / hold / finish / light |
| 🎚️ **[Color Modes](Color-Modes)** | FADE, WASH, INJECT — how palette changes move through the picture |
| 🧰 **[Asset Studio](Asset-Studio)** | The SVG asset editor: merge with chamfer, live blend preview |
| 🗂️ **[Loot Folder](Loot-Folder)** | A local folder as the library: assets, palettes and audio, scanned in place |
| 🎲 **[Taste & the Dice](Taste-and-the-Dice)** | Two heads in one taste.json, dice that order but never gate, and Davis citing his reasons |
| 🪟 **[The Room](The-Room)** | The directors' room as a shipped codec: faces, a bus transcript, a story machine, a lore bank |
| 🧠 **[MegaMind](MegaMind)** | A local model of your own: the Ollama link, persona wiring, vision judging, embeddings, recaps |
| 🦋 **[Creatures](Creatures)** | One seeded skeleton, four body plans, dish-grown limbs, and ALife underneath |
| 🌅 **[First Light](First-Light)** | Living boot — the instrument wakes up playing |

---

*New to the codebase? Start with [The Idea](Philosophy-Manifesto), then [Architecture](Architecture-Composition-Root). Want a guided walkthrough? Jump to [Tutorials](Tutorials-Overview).*
