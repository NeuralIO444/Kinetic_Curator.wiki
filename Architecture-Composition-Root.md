# Composition Root & Shell Architecture

Kinetic Curator adheres strictly to a decoupled architecture where the UI presentation shell and the core business logic calculation kernel remain completely independent.

## Core Shell (`src/components/shell`)
* **Zero Business Logic:** The shell container manages layout frames, zones, and panel mounting without containing any domain math or store mutation code.
* **Panel Registry:** Custom panels are registered data-first using the `PanelRegistry` mapping system (`id`, `title`, `icon`, `component`, `zone`).
