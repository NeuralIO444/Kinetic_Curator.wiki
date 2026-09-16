# Palette System

Color harmony and swatch serialization are managed through the palette domain.

## Capabilities
* Per-swatch overrides (`paletteOverrides`) that never mutate the underlying catalog palette, plus swatch locks (`paletteLocks`) so a harmony shuffle can regenerate around a color the operator wants to keep. Edited live from MasterBar, not a dedicated panel.
