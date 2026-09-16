# State Management & Store Slices

State management in Kinetic Curator is powered by modular **Zustand** slices.

## Key Principles
* **Decoupled History Stack (`state/history.js`):** Tracks high-level layout adjustments for undo/redo while bypassing high-frequency data streams. Entries are layer-tagged so undo/redo never cross layer switches.
* **Emit-Only UI Panels:** Panels emit typed events across an internal `eventBus`, which are translated via `wireEventBus` into actions consumed by store slices.
* **State Firewall (`validateLayoutParams`):** Every `layoutParams` write — sliders, presets, randomize, morph, evolve targets — funnels through `setLayoutParam`/`setLayoutParams`, which clamps out-of-range values and rejects structurally invalid ones (NaN, wrong type, unknown mode) rather than silently corrupting state.
* **Render-Only Overlays:** Ephemeral, per-frame effects (ambient life drift, the performance governor's density clamp) never touch persisted `layoutParams` — they live in separate store fields (`driftOverlay`, `perfClampOverride`) merged in only for rendering, so undo, autosave, and export always see the true authored values.
* **Crash-Only Autosave:** Boot either restores a document that parsed and normalized cleanly, or starts from factory defaults and says so via a MasterBar status pill — never silently applies a half-understood project.

See also: [Live Hardening & the Watchdog](Architecture-Live-Hardening).
