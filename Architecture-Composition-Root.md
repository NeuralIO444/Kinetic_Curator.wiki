# Composition Root & Shell Architecture

The UI presentation shell and the core calculation kernel stay decoupled: the shell manages layout and panels without containing any domain math.

## Core Shell (`src/composition/Shell.jsx`)

- **Zero business logic.** The shell manages layout frames, zones, and panel mounting — no domain math, no store mutation code.
- **Panel registry.** Panels are registered data-first via `PanelRegistry` (`id`, `title`, `icon`, `component`, `zone`). Adding a panel is one registry entry; the shell knows nothing about features.
- **PaletteStrip.** The persistent top strip (not a registry panel) — palette chips, harmony, shuffle, save, and the VJ MIX crossfade slider.
- **MasterBar.** The persistent bottom toolbar below the view (not a registry panel) — tape readout, FPS, budget, pause/seed/quality controls, and live status pills (autosave, performance, mic).
- **CanvasPanel is the primary zone** — the live WebGL viewport. All capture (SNAP, REC, finals) reads real GPU pixels.

## The panels today

As of the second wave of the [#248 consolidation](https://github.com/NeuralIO444/Kinetic_Curator/issues/248) (BUILD shipped, PLAY's first slice shipped, ASSETS reverted to a tab):

| Panel | Role |
|---|---|
| CANVAS | The live WebGL stage (primary zone) |
| BUILD | Layout modes, params, presets, randomize, **and** the layer stack (blend modes, mattes, PATCH row) — absorbed LAYOUT (Phase 2) and LAYERS (Phase 3) |
| ASSETS | Asset pool browser, weights, Asset Studio editor |
| STIMULI | Audio-reactive controls, shimmer, mic/source |
| DAVIS | Evolve engine: beat arbiter, phrase clock, setlists, morph |
| PLAY | New (Phase 4, first slice only): Evolve chips + shimmer readout, beat router. Still slated to absorb the rest of STIMULI and DAVIS in later phases |
| OUTPUT | SNAP, RENDER FINAL (+UNCAPPED), BATCH, WebM REC, project import/export, print desk |

That's 7 tabs, not yet 4 — the consolidation is mid-flight (see below). LAYOUT and LAYERS as standalone panels are gone for good; STIMULI and DAVIS remain until PLAY's later phases absorb them.

**ASSETS was briefly a drawer, then reverted.** Phase 1 (PR #415) moved it from a tab to a persistent-trigger overlay. Matt's play-test call (#467/#468, 2026-09-23) reversed it: the drawer trigger was too hidden for a panel operators open often. ASSETS is back in the tab strip at `zone: 'secondary'`. The drawer mechanism itself — `Shell.jsx`'s generic `DrawerOverlay.jsx`, the `zone: 'drawer'` registry value — still exists in the codebase, unused, ready for a future panel that actually fits the "open briefly, close" pattern.

Dev-only panels (lazy chunks, never in production builds): **SHADER LAB** (GLSL playground) and **X-RAY** (the governor's live pass chain with per-pass cost).

## The 4-panel consolidation (in progress)

The Teenage Engineering consolidation — tracked in **issue #248**, phased plan in [`docs/PANEL_CONSOLIDATION_PLAN.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/PANEL_CONSOLIDATION_PLAN.md) — merges seven tabs down to four:

| Panel | Absorbs | Contains | Status |
|---|---|---|---|
| **BUILD** | Layout + Layers | Layout modes, params, preset browser, layer stack, blend modes, mattes, PATCH row | **Shipped** (Phases 2–3, PRs #443/#445) |
| **PLAY** | Stimuli + Davis | Evolve chips + shimmer readout, morph, phrase clock, audio-reactive controls, ACCUM gestures (FREEZE / CLEAR / SWELL), performance sliders, the governor's constraint readout | **In progress** — Phase 4 (Evolve chips + beat router only, PR #447) shipped; Phases 5–10 (the rest of Stimuli and Davis) not started |
| **ASSETS** | (drawer/modal attempt, reverted) | Asset pool browser, weights, Asset Studio editor | **Reverted to tab** (Phase 1 shipped as #415, reversed as #467/#468) |
| **OUTPUT** | (unchanged) | Capture: stills, batch, recordings, print desk | N/A — no move needed |

Also shipped: **Phase 0**, the docs-only groundwork every later phase points at — a PR template with a required **Loop** section (perform/capture/learn/guide) and [`docs/DECISIONS.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/DECISIONS.md), an append-only log seeded with the 4-tab-cap rule, the governor cost-tier contract summary, and a taste-v1 file-format spec.

The budget rule: **the tab strip is capped at 4 tabs.** A new tab requires retiring an old one. New features go into an existing panel or a modal — never a new tab by default. Hotkeys stay stable through the move; controls move, nothing is deleted. The plan phases land strictly in order, one merged PR before the next branch opens — `PanelRegistry.js` and `helpCopy.js` are touched by nearly every phase, so sequential landing avoids merge conflicts on those two files entirely. The Phase 1 reversal is itself evidence the plan is willing to walk a phase back on a real play-test finding rather than force a bad UX through because it shipped.

## The scene contract

The single interface everything talks through: a versioned, deterministic JSON contract (`app/src/gl/sceneContract.js`) between the project data and the WebGL backend. Same inputs → byte-identical contract JSON. The live loop, the export stills path, and the studio farm all render from it — that's what makes "what you play is what renders" a structural fact rather than a promise.
