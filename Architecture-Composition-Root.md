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
| STIMULI | Audio-reactive controls, shimmer, mic/source |
| DAVIS | Evolve engine: beat arbiter, phrase clock, setlists, morph |
| OUTPUT | SNAP, RENDER FINAL (+UNCAPPED), BATCH, WebM REC, project import/export, print desk |

**ASSETS is a drawer, not a tab** (shipped — #248 Phase 1). A persistent trigger button, reachable from whichever tab is active, opens the asset pool (browser, weights, Asset Studio editor) as a centered overlay; Escape or clicking outside it closes back to whatever tab was open. `app/src/composition/PanelRegistry.js` marks it `zone: 'drawer'`; `Shell.jsx` renders any `drawer`-zone entry through the generic `DrawerOverlay.jsx`, which knows nothing about Assets specifically — a second drawer panel later reuses the same chrome for free.

Dev-only panels (lazy chunks, never in production builds): **SHADER LAB** (GLSL playground) and **X-RAY** (the governor's live pass chain with per-pass cost).

## The 4-panel consolidation (in progress)

Six remaining panels (ASSETS already moved) are still one too many. The Teenage Engineering consolidation — tracked in **issue #248**, phased plan in [`docs/PANEL_CONSOLIDATION_PLAN.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/PANEL_CONSOLIDATION_PLAN.md) — merges the surface down to four:

| Panel | Absorbs | Contains | Status |
|---|---|---|---|
| **PLAY** | Stimuli + Davis | Evolve chips + shimmer readout, morph, phrase clock, audio-reactive controls, ACCUM gestures (FREEZE / CLEAR / SWELL), performance sliders, the governor's constraint readout | Not started (Phases 4–10) |
| **BUILD** | Layout + Layers | Layout modes, params, preset browser, layer stack, blend modes, mattes | Not started (Phases 2–3) |
| **ASSETS** | (demoted to drawer/modal) | Asset pool browser, weights, Asset Studio editor | **Shipped** (Phase 1) |
| **OUTPUT** | (unchanged) | Capture: stills, batch, recordings, print desk | N/A — no move needed |

Also shipped: **Phase 0**, the docs-only groundwork every later phase points at — a PR template with a required **Loop** section (perform/capture/learn/guide) and [`docs/DECISIONS.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/DECISIONS.md), an append-only log seeded with the 4-tab-cap rule, the governor cost-tier contract summary, and a taste-v1 file-format spec.

The budget rule: **the tab strip is capped at 4 tabs.** A new tab requires retiring an old one. New features go into an existing panel or a modal — never a new tab by default. Hotkeys stay stable through the move; controls move, nothing is deleted. The plan phases land strictly in order, one merged PR before the next branch opens — `PanelRegistry.js` and `helpCopy.js` are touched by nearly every phase, so sequential landing avoids merge conflicts on those two files entirely.

## The scene contract

The single interface everything talks through: a versioned, deterministic JSON contract (`app/src/gl/sceneContract.js`) between the project data and the WebGL backend. Same inputs → byte-identical contract JSON. The live loop, the export stills path, and the studio farm all render from it — that's what makes "what you play is what renders" a structural fact rather than a promise.
