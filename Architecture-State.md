# State Management & Store Slices

State management in Kinetic Curator is powered by modular **Zustand** slices.

## Key Principles
* **Decoupled History Stack (`state/history.js`):** Tracks high-level layout adjustments for undo/redo while bypassing high-frequency data streams.
* **Emit-Only UI Panels:** Panels emit typed events across an internal `eventBus`, which are translated via `wireEventBus` into actions consumed by store slices.
