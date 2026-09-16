# Layout & Accumulation Buffers

The layout domain coordinates geometric placement, transform matrices, and visual trail accumulation.

## Features
* **Accumulation Buffers (`useAccumulationBuffer`):** A persistent offscreen canvas that fades the previous frame, then composites the live SVG on top each tick — the live `<svg>` itself hides while ACCUM is on, since the pixel buffer is the whole picture, not an overlay. History lives only in that buffer, so export must read it explicitly (`exportAccumulationCanvas`) — WEBM recording does not capture it.
* **Multi-Layer Compositing:** Each layer keeps its own mode/params/asset pool and composites onto the stack below with its own blend mode and opacity; switching the active layer swaps a snapshot in and out of the shared live fields rather than duplicating state per layer.
