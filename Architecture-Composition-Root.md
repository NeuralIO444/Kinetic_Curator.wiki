# Composition Root & Shell Architecture

The UI presentation shell and the core calculation kernel stay decoupled: the shell manages layout and panels without containing any domain math.

## Core Shell (`src/composition/Shell.jsx`)

- **Zero business logic.** The shell manages layout frames, zones, and panel mounting — no domain math, no store mutation code.
- **Panel registry.** Panels are registered data-first via `PanelRegistry` (`id`, `title`, `icon`, `component`, `zone`). Adding a panel is one registry entry; the shell knows nothing about features.
- **PaletteStrip.** The persistent top strip (not a registry panel) — palette chips, harmony, shuffle, save, and the VJ MIX crossfade slider.
- **MasterBar.** The persistent bottom toolbar below the view (not a registry panel) — tape readout, FPS, budget, pause/seed/quality controls, and live status pills (autosave, performance, mic).
- **CanvasPanel is the primary zone** — the live WebGL viewport. All capture (SNAP, REC, finals) reads real GPU pixels.

## The panels today

| Panel | Role |
|---|---|
| CANVAS | The live WebGL stage (primary zone) |
| LAYOUT | Layout modes, params, presets, randomize |
| LAYERS | Layer stack, blend modes, mattes |
| ASSETS | Asset pool browser, weights, Asset Studio editor |
| STIMULI | Audio-reactive controls, shimmer, mic/source |
| DAVIS | Evolve engine: beat arbiter, phrase clock, setlists, morph |
| OUTPUT | SNAP, RENDER FINAL (+UNCAPPED), BATCH, WebM REC, project import/export, print desk |

Dev-only panels (lazy chunks, never in production builds): **SHADER LAB** (GLSL playground) and **X-RAY** (the governor's live pass chain with per-pass cost).

## The 4-panel consolidation (in progress)

Seven panels are too many. The Teenage Engineering consolidation — tracked in **issue #248** — merges the surface down to four:

| Panel | Absorbs | Contains |
|---|---|---|
| **PLAY** | Stimuli + Davis | Evolve chips + shimmer readout, morph, phrase clock, audio-reactive controls, ACCUM gestures (FREEZE / CLEAR / SWELL), performance sliders, the governor's constraint readout |
| **BUILD** | Layout + Layers | Layout modes, params, preset browser, layer stack, blend modes, mattes |
| **ASSETS** | (demoted to drawer/modal) | Asset pool browser, weights, Asset Studio editor |
| **OUTPUT** | (unchanged) | Capture: stills, batch, recordings, print desk |

The budget rule: **the tab strip is capped at 4 tabs.** A new tab requires retiring an old one. New features go into an existing panel or a modal — never a new tab by default. Hotkeys stay stable through the move; controls move, nothing is deleted.

## The scene contract

The single interface everything talks through: a versioned, deterministic JSON contract (`app/src/gl/sceneContract.js`) between the project data and the WebGL backend. Same inputs → byte-identical contract JSON. The live loop, the export stills path, and the studio farm all render from it — that's what makes "what you play is what renders" a structural fact rather than a promise.
