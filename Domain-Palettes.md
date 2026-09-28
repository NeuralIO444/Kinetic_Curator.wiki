# Palette System

Color harmony and swatch serialization are managed through the palette domain.

## Capabilities

- **Per-swatch overrides** (`paletteOverrides`) that never mutate the underlying catalog palette.
- **Swatch locks** (`paletteLocks`) — a harmony shuffle regenerates around a color you want to keep.
- **Harmony schemes + shuffle**, `paletteShift`, and a **user palette library** (save / switch / import-export).
- Edited live from the **palette strip at the top of the app**, beside the canvas — not a dedicated panel.

## VJ MIX — palette switches as crossfades (#278)

Clicking a palette chip doesn't just restyle the next frame — it **recolors the live swarm in place** and **crossfades the running animation** from the old palette to the new one:

- The **MIX slider** (0–8s, next to the palette chips) sets how long the dissolve takes. **0s cuts instantly**, like the old behavior; 2s is a smooth normal blend; 8s is a long dissolve.
- The crossfade uses smootherstep easing, so it never reads as a mechanical linear wipe.
- **Rapid clicks mid-blend don't jump or flash** — a new click retargets the in-flight dissolve instead of restarting it.
- Trails stay coherent through the dissolve: the ACCUM feedback keeps the old palette's trails while the live frame dissolves into the new one.

## Color modes — FADE / WASH / INJECT

The palette strip's mode switch changes *how* a palette change moves through the picture. The MIX slider (0–8s) is the shared time for all three; 0s cuts instantly.

- **FADE** — the whole picture melts. The live swarm recolors in place and the render crossfades from the old palette to the new one. Rapid clicks mid-blend retarget the in-flight dissolve instead of flashing.
- **WASH** — color soaks from the middle outward. A dye front chases through the marks; the old palette's ACCUM trails linger while the wash moves through.
- **INJECT** — the field dyes first, then the swarm catches up. The new color spreads through the moving marks last.

Same slider, three choreographies. Pick per moment, not per project.

**Canon is sacred; overlay is play.** The shipped asset catalog never receives session junk — your own traces live on the project as `user:*`.
