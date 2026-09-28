# Asset Studio

The SVG asset editor, opened from the ASSETS panel. This is where the shipped asset catalog gets authored — and where session work stays out of it.

## The rule

**Canon is sacred; overlay is play.** The shipped asset catalog never receives session junk. Your own traces live on the project as `user:*` overlays — the canon stays clean.

## What it does

- **Merge** — combine parts with chamfered joins, so merged silhouettes read as one shape instead of stacked cutouts.
- **Live blend preview** — see the merge/blend result as you adjust it, before committing.
- Standard tile operations from the pool grid: toggle, weight, solo, duplicate, edit, rename, swap, delete — plus NEW and IMPORT (drag/drop/paste SVG ingest, category filters, search).

Asset Studio ships as a lazy modal (`app/src/panels/AssetStudioModal.jsx`) — opened from the ASSETS tab, closed when you're done. The drawer mechanism in the shell stays idle for a panel that actually fits the "open briefly, close" pattern.
