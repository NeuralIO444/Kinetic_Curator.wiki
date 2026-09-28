# The Curator Engine & MLX

*Plain-language version of [docs/MLX_OPPORTUNITIES.md](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MLX_OPPORTUNITIES.md) and the two Mac Studio runbooks. Covers the "learn" leg of the loop.*

## The honest architectural fact

**MLX can never run inside the app.** MLX is Python/Swift and Apple-Silicon-only; Kinetic Curator is a browser web app with a public demo. So MLX is a *local superpower*: it runs on the Mac Studio, and its *outputs* — embedding indexes, taste weights, shortlists — cross into the browser as plain data files. Anything that must work in the public demo works from precomputed data, or not at all.

## What the Mac Studio is for

- **The Curator taste model.** Render a batch, label keeps vs passes, train a small model on *your* eye, rank a fresh batch so the good stuff floats to the top. The only real test: you look at the top 20 and say it found keepers.
- **Semantic golden tests.** The shader harness renders test frames; MLX SigLIP turns each into an embedding; CI checks "does this still read as the same artwork" with plain cosine math. Catches looks-wrong that pixel-diffing misses.
- **Learned cost model.** The harness measures every shader's real GPU cost; a tiny regression model learns cost from shader source alone, so CI can predict a new shader's cost tier without any GPU. The governor's tiers stop being hand-declared.
- **Audio envelope extraction.** Offline envelope generation (librosa) produces beat/rms/flux sidecars the app reads live.

## What it is not for

- Generating the art itself with diffusion — the hand-authored assets *are* the identity.
- A generic "beauty score." LAION-average taste is the opposite of a personal instrument.
- Real-time in-browser inference. Heavy compute leaves the browser; the tab sets scalars.

## The two runbooks (Mac Studio)

1. **[MLX Curator runbook](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MLX_CURATOR_RUNBOOK.md)** — embed a batch → label likes → train → rank top-20 → diversified keepers. First embedding downloads ~2 GB of SigLIP weights; old 768-dim CLIP indexes are incompatible with the new 1152-dim MLX ones and must be re-embedded.
2. **[MLX Harness runbook](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MLX_HARNESS_RUNBOOK.md)** — produces the two committed artifacts (`mlx_artifacts/golden_embeddings.json`, `mlx_artifacts/cost_model.json`).

## Loud skip, not silent pretending

Until those artifacts exist, the MLX CI checks **skip loudly** — a banner says exactly what's missing and how to run the runbook. The system never pretends to pass what it hasn't measured.

## The live side: the governor's event log

The curator engine is visible where you perform. The governor keeps a bounded diary of every shed/restore — timestamp, FPS window, cut, clearance — with JSON export, plus the dev-only DEV tab (merged Shader Lab + X-Ray + Gov Tune, #692), where X-Ray shows the live pass chain with per-pass cost. Recording and display only; shed behavior untouched. See [Live Hardening & the Governor](Architecture-Live-Hardening).
