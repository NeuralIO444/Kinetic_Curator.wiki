# Color Modes

How a palette change moves through the picture. The switch lives on the palette strip, next to the MIX slider — the slider (0–8s) is the shared time for all three modes. 0s cuts instantly.

- **FADE** — *Whole picture melts. Slider is seconds.* The live swarm recolors in place and the render crossfades from the old palette to the new one, smootherstep-eased so it never reads as a mechanical wipe. Rapid clicks mid-blend retarget the in-flight dissolve instead of flashing. Since #632 FADE is a per-node, colour-only transition: no wavefront, each node has its own seeded delay and a long adoption so the fade spans the MIX time (no rebake, no size change).
- **WASH** — *Color soaks from the middle outward — the dye front chases through the marks. Same slider.* The old palette's ACCUM trails linger while the wash moves through the live frame.
- **INJECT** — *The field dyes first, then the swarm catches up — the new color spreads through the moving marks. Same slider.*

Same slider, three choreographies. See [Palette System](Domain-Palettes) for the strip's other half (swatches, locks, harmony, the user library).
