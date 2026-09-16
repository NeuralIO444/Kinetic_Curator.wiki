# Composition Root & Shell Architecture

Kinetic Curator adheres strictly to a decoupled architecture where the UI presentation shell and the core business logic calculation kernel remain completely independent.

## Core Shell (`src/composition/Shell.jsx`)
* **Zero Business Logic:** The shell container manages layout frames, zones, and panel mounting without containing any domain math or store mutation code.
* **Panel Registry:** Custom panels are registered data-first using the `PanelRegistry` mapping system (`id`, `title`, `icon`, `component`, `zone`). Current panels: CANVAS (primary), LAYOUT, LAYERS, ASSETS, STIMULI, DAVIS, OUTPUT (secondary, tabbed).
* **MasterBar:** The persistent top strip (not a registry panel) — pause/seed/quality controls, palette swatch editing, and live status pills (autosave, performance, mic).
