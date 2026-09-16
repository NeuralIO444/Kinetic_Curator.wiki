# Live Hardening & the Watchdog

A live set can run for hours under a poisoned project, a mid-performance render error, or a frame-rate cliff. The instrument is built to survive all three without losing the operator's work.

## Nested Fail-Soft
A single `ErrorBoundary` used to wrap the whole editor — one bad layer or one broken panel took down the entire session. Now each panel (`Shell.jsx`) and each `<Layer>` (`CanvasPanel.jsx`) has its own boundary, so a render error stays local to whatever actually broke. Only the top-level Shell boundary is marked `critical` — a crash there escalates to the watchdog below; a per-layer crash never does, since the point of nesting is that one bad layer must not freeze the rest of the session.

## Two-Tier Performance Watchdog (`usePerformanceGovernor`)
* **Tier 1 — shed** (FPS < 16 sustained 2s): a render-only load-shed. ACCUM, gloss, and mirror turn off across every visible layer (not just the active one). Auto-clears the instant FPS recovers.
* **Tier 2 — trip** (FPS ≈ 0 sustained, or a critical render error): `tripWatchdog()` hard-stops playback and Evolve. Unlike Tier 1, this does **not** auto-resume — it requires a manual Play/Evolve toggle, the same one-way-trip semantics as the Escape panic key. A trip mid-export also cancels any in-flight RENDER FINAL/BATCH restore immediately, so the live sliders never get stuck at FINAL density.

## Panic Key
`Escape` is the single panic gesture: force-pause, force-exit fullscreen, close the hotkey sheet and the first-run overlay — always, regardless of current state.

## Live-Only Overlays
Ambient life drift and the governor's last-resort density clamp never touch `layoutParams` — see [State Management & Store Slices](Architecture-State).
