# Composition Root & Shell Architecture

The UI presentation shell and the core calculation kernel stay decoupled: the shell manages layout and panels without containing any domain math.

## Core Shell (`src/composition/Shell.jsx`)

- **Zero business logic.** The shell manages layout frames, zones, and panel mounting — no domain math, no store mutation code.
- **Panel registry.** Panels are registered data-first via `PanelRegistry` (`id`, `title`, `icon`, `component`, `zone`). Adding a panel is one registry entry; the shell knows nothing about features.
- **PaletteStrip.** The persistent top strip (not a registry panel) — palette chips, harmony, shuffle, save, the **color mode switch** (FADE / WASH / INJECT — how the next palette change moves through the picture), and the VJ MIX slider (0–8s, the shared color time). See [Color Modes](Color-Modes).
- **MasterBar.** The persistent bottom toolbar below the view (not a registry panel) — tape readout, FPS, budget, pause/seed/quality controls, and live status pills (autosave, performance, mic).
- **CanvasPanel is the primary zone** — the live WebGL viewport. All capture (SNAP, REC, finals) reads real GPU pixels.

## The panels today

Seven production tabs. CANVAS is the primary zone; everything else is a secondary tab.

| Panel | Role |
|---|---|
| CANVAS | The live WebGL stage (primary zone). All capture reads real GPU pixels. |
| BUILD | Layout modes (incl. the phyllotaxis sampler + DIVERGENCE slider), params, presets, randomize, and the layer stack (blend modes, mattes, PATCH row) — absorbed LAYOUT (Phase 2) and LAYERS (Phase 3) |
| ASSETS | Asset pool browser, weights, Asset Studio editor. Briefly a drawer (Phase 1, #415), reverted to a tab after a play-test call (#467/#468, 2026-09-23) — the drawer trigger was too hidden. The drawer mechanism stays in `Shell.jsx`, idle. |
| STIMULI | Audio-reactive controls, shimmer, mic/source |
| DIRECTOR (was DAVIS, #830) | Voices (flagship, load-only, ✎ fork into MY VOICES), GENERATE (Evolve + progress), PERFORM. Evolve engine: beat arbiter, phrase clock, setlists, morph (trimmed; EVOLVE/MORPH/PHRASE now live in PLAY) |
| PLAY | The performance surface (Phases 4–5 shipped): Evolve chips + shimmer readout + SOURCE/INTERVAL, beat router, MORPH EVOLVE, PHRASE LOOP. Still slated to absorb STIMULI and DAVIS as named sections in later phases — no deletion, controls move. |
| PIPELINE | Capture and stage output: SNAP, RENDER FINAL (+UNCAPPED), BATCH, WebM REC, project import/export, print desk, fullscreen stage, SETUP section. The old OUTPUT panel, refactored in #542. |

Dev-only (never in production builds): **DEV** — one tab merging Shader Lab (GLSL playground), X-Ray (the governor's live pass chain with per-pass cost), and Gov Tune (#692).

## The consolidation, settled (was #248)

The Teenage Engineering consolidation is **closed** (issue #248, closed 2026-09-23). What landed: BUILD absorbed LAYOUT and LAYERS; PLAY was created and took EVOLVE chips + beat router (Phase 4) then MORPH EVOLVE + PHRASE LOOP (Phase 5, #497); the ASSETS drawer experiment was tried and reversed on a real play-test finding. The accepted end state, per Matt's 2026-09-23 call on the issue: **STIMULI folds into PLAY as named sections** (control clusters don't fit anywhere else) and **DAVIS becomes a named homage section in PLAY** (its canvas-behavior piece already exists as layout mode `ca`) — sections, not deletions. The §3 delete-phase of the old plan doc was overturned; the plan doc's acceptance boxes ride the implementation PR.

The budget rule still stands: **the tab strip is capped.** A new tab requires retiring an old one. New features go into an existing panel or a modal — never a new tab by default.

## The scene contract

The single interface everything talks through: a versioned, deterministic JSON contract (`app/src/gl/sceneContract.js`) between the project data and the WebGL backend. Same inputs → byte-identical contract JSON. The live loop, the export stills path, and the studio farm all render from it — that's what makes "what you play is what renders" a structural fact rather than a promise.
