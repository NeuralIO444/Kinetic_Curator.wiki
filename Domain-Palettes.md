# Palette System

Color harmony and swatch serialization are managed through the palette domain.

## Capabilities

- **Per-swatch overrides** (`paletteOverrides`) that never mutate the underlying catalog palette.
- **Swatch locks** (`paletteLocks`) — a harmony shuffle regenerates around a color you want to keep.
- **Harmony schemes + shuffle**, `paletteShift`, and a **user palette library** (save / switch / import-export).
- Edited live from the MasterBar, not a dedicated panel.

**Canon is sacred; overlay is play.** The shipped asset catalog never receives session junk — your own traces live on the project as `user:*`.
