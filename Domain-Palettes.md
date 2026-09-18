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

**Canon is sacred; overlay is play.** The shipped asset catalog never receives session junk — your own traces live on the project as `user:*`.
