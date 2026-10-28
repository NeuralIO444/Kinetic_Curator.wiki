# The Curator Engine & MLX

*Plain-language version of [docs/MLX_OPPORTUNITIES.md](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MLX_OPPORTUNITIES.md) and the two Mac Studio runbooks. Covers the "learn" leg of the loop.*

## The honest architectural fact

**MLX can never run inside the app.** MLX is Python/Swift and Apple-Silicon-only; Kinetic Curator is a browser web app with a public demo. So MLX is a *local superpower*: it runs on the Mac Studio, and its *outputs* — embedding indexes, taste weights, shortlists — cross into the browser as plain data files. Anything that must work in the public demo works from precomputed data, or not at all.

## What the Mac Studio is for

- **The Curator taste model.** Render a batch, label keeps vs passes, train a small model on *your* eye, rank a fresh batch so the good stuff floats to the top. The only real test: you look at the top 20 and say it found keepers.
- **Semantic golden tests.** The shader harness renders test frames; MLX SigLIP turns each into an embedding; CI checks "does this still read as the same artwork" with plain cosine math. Catches looks-wrong that pixel-diffing misses.
- **Learned cost model.** The harness measures every shader's real GPU cost; a tiny regression model learns cost from shader source alone, so CI can predict a new shader's cost tier without any GPU. The governor's tiers stop being hand-declared. A runtime sibling now exists — a cost-head evaluator that could price a whole recipe before its first frame — merged **inert**: no trained model, nothing calls it yet (#1578, #1583).
- **Audio envelope extraction.** Offline envelope generation (librosa) produces beat/rms/flux sidecars the app reads live.

## What it is not for

- Generating the art itself with diffusion — the hand-authored assets *are* the identity.
- A generic "beauty score." LAION-average taste is the opposite of a personal instrument.
- Real-time in-browser inference. Heavy compute leaves the browser; the tab sets scalars.

## The two runbooks (Mac Studio)

1. **[MLX Curator runbook](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MLX_CURATOR_RUNBOOK.md)** — embed a batch → label likes → train → rank top-20 → diversified keepers. First embedding downloads ~2 GB of SigLIP weights; old 768-dim CLIP indexes are incompatible with the new 1152-dim MLX ones and must be re-embedded.
2. **[MLX Harness runbook](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MLX_HARNESS_RUNBOOK.md)** — produces the two committed artifacts (`mlx_artifacts/golden_embeddings.json`, `mlx_artifacts/cost_model.json`).

## The second head: XGBoost trees in taste.json (#1579–#1581)

The taste file now carries two kinds of head. The original linear head scores a Look from its named recipe features. The tree head is an XGBoost ensemble **distilled from the SigLIP probe on the Mac Studio** and printed as plain trees inside the same `taste.json` — you can open the file and read every split. The app never loads the XGBoost library; a small tree walk does the scoring.

The rules did not move when the head got stronger:

- **Scores order, never gate.** The dice still deal — randomly, inside family strata whose shares are fixed. The head only orders what it is dealt.
- **Stamps, not vibes.** Every tray candidate and crown record carries its score, the taste version, and which head kind judged it.
- **The head must beat the incumbent.** A tree head ships only if its held-out fidelity beats the linear head's. Otherwise the file keeps the linear head and nothing changes on stage.
- **Reasons are citable.** Davis quotes the clauses behind a pick ("high density · mirrored") — compiled from the splits that actually fired, never written after the fact.
- **FULL WEIRD stays unscoreable.** Reserved slots break the rules on purpose; no head scores them.

There is also a census agreement readout: how far the head's ordering and the room's actual keeps agree (a Mann–Whitney AUC over the ledger). It is a backstage instrument — nothing on stage changes because of it.

Honest state: the machinery is merged and verified. The first *trained* tree head still comes from a Studio run — the shipped file's old head was invalidated when recipe features moved to v4, so until that run, CURATE falls back to the rules personas and says so. The full dice-side story lives on [Taste & the Dice](Taste-and-the-Dice).

## The Mind trio: first live stages (#1483)

One correction to any older telling of this page's world: the Mind trio is no longer unbuilt paper. Stages 1–2 and their acceptance shipped (PRs #1783–#1785): a spectrum summary (centroid, flux, flatness) rides in the show block, LOIS judges the spectrum itself — a held or noise-wall spectrum reads flat, a moving one rides — and the trio wakes on the next bar and stops when the audio goes off. That layer is live code on the in-app side of the wall; the MLX leg above remains the offline trainer whose exports cross as data. **MegaMind** — the heavier, deferred expansion behind the same personas — stays parked, exactly as ruled.

## Loud skip, not silent pretending

Until those artifacts exist, the MLX CI checks **skip loudly** — a banner says exactly what's missing and how to run the runbook. The system never pretends to pass what it hasn't measured.

## The live side: the governor's event log

The curator engine is visible where you perform. The governor keeps a bounded diary of every shed/restore — timestamp, FPS window, cut, clearance — with JSON export, plus the dev-only DEV tab (merged Shader Lab + X-Ray + Gov Tune, #692), where X-Ray shows the live pass chain with per-pass cost. Recording and display only; shed behavior untouched. See [Live Hardening & the Governor](Architecture-Live-Hardening).
