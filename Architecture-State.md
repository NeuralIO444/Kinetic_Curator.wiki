# State Management & Store Slices

State is powered by modular **Zustand** slices, plus a `useApp` dispatch facade and a typed event bus.

## Key principles

- **Bounded undo/redo (`state/history.js`).** Parameter, layer, and palette actions only — not per-frame live tweaks. Depth and memory cap declared up front (50-entry depth, 8 MiB cap). Entries are layer-tagged so undo/redo never cross layer switches.
- **Emit-only UI panels.** Panels emit typed events across the internal `eventBus`, translated via `wireEventBus` into actions consumed by store slices.
- **State firewall (`validateLayoutParams`).** Every `layoutParams` write — sliders, presets, randomize, morph, evolve targets — funnels through `setLayoutParam`/`setLayoutParams`, which clamp out-of-range values and reject structurally invalid ones (NaN, wrong type, unknown mode) rather than silently corrupting state.
- **Render-only overlays.** Ephemeral, per-frame effects (ambient life drift, the governor's density clamp) never touch persisted `layoutParams` — they live in separate store fields (`driftOverlay`, `perfClampOverride`) merged in only for rendering, so undo, autosave, and export always see the true authored values.
- **Crash-only autosave.** Boot either restores a document that parsed and normalized cleanly, or starts from factory defaults and says so via a MasterBar status pill — never silently applies a half-understood project.

See also: [Live Hardening & the Governor](Architecture-Live-Hardening).
