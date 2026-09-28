# The Idea — manifesto, curator engine, and the feature gate

*Plain-language version of the repo's philosophy docs — see the note below on which source file backs this page.*

> **Note (2026-09-22):** `docs/MANIFESTO.md` — the source for the thesis and seven principles below — was deleted and replaced by [`docs/MANIFESTO_MVP.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/MANIFESTO_MVP.md) while resolving a case-insensitive-filesystem collision (`MANIFESTO.md`/`manifesto.md` colliding as one file on macOS). The MVP manifesto is a shorter, differently-scoped pitch (Curated Chaos, Ghost Station, audio reactivity) and does **not** cover the governor-as-curator thesis or seven principles this page describes — that content currently survives only in git history (`git show <pre-921996e>:docs/MANIFESTO.md`). [`docs/PHILOSOPHY.md`](https://github.com/NeuralIO444/Kinetic_Curator/blob/main/docs/PHILOSOPHY.md) is still current and still backs the sections below that cite it.

## The thesis

**The governor is the curator.** Not a safety valve — a taste.

When resources run short — a heavy scene, a hot GPU, a 40-minute set — the governor decides what survives, and it decides with taste. Teenage Engineering builds the instrument; Davis tells you what it's for: program the rules, let the system surprise you, freeze the beautiful moment.

## Two adversarial dynamics

The curator engine runs on two forces pulling in opposite directions:

1. **The Teenage Engineering dynamic — the enforcer.** Measured cost, the shed order, the honest readout. It asks one question: *what can we afford right now?*
2. **The Davis dynamic — the curator.** The taste model, the keep/pass ledger, semantic judgment. It asks one question: *what's worth keeping?*

They're adversarial the way a good producer and a good editor are adversarial: one protects the budget, the other protects the art. The engine lives in the negotiation — when the enforcer says "cut something" and the curator says "not that one," the system learns what matters. **Neither side wins outright. The tension is the product.**

## The Davis creed

Distilled from Joshua Davis's practice — dynamic abstraction, as a working creed:

1. **The code is the artwork.** Creativity lives in the system behind the images, not any single output. The swarm bake, the ACCUM passes, the FX layers — those are the art. Renders are specimens.
2. **Controlled chaos.** Set the rules — palette, physics, boundaries — then let the system surprise you. Same look and feel every time, never the same image twice. Seeded, replayable, honest.
3. **The artist is the curator.** Run the system hundreds of times, freeze the keeper, throw the rest away. Taste is selection — and now the governor curates too, in real time, on stage.
4. **Constraints are the aesthetic.** Capped tabs. Declared cost tiers. A documented shed order. Limitations shown honestly are a feature of the instrument, not an apology.
5. **Make the tools your own.** The taste model learns from *your* keeps only. Never clicks, never anyone else's renders. The instrument carries your hand.
6. **Share the code.** MIT. Open source. Software by creatives, for creatives.

## The Teenage Engineering half

Deliberate limitations, performed honestly. Not a Houdini or After Effects kitchen-sink — a small instrument with hard edges:

- **One instrument.** The live canvas is the GPU pipeline. No studio-first/live-canvas split.
- **Few panels, hard edges.** Seven production tabs: CANVAS + BUILD + ASSETS + STIMULI + DAVIS + PLAY + PIPELINE (DEV is dev-only). The #248 consolidation closed with STIMULI and DAVIS slated to fold into PLAY as named sections — nothing deleted, controls move. OUTPUT became PIPELINE (#542). The tab strip stays capped: a new tab means retiring an old one.
- **Honest controls.** A control that doesn't drive the engine is disabled or labeled. A slider never promises more than the shader delivers.
- **Sleeper UI.** One enum beats six sliders.

## The feature gate

Every change answers, in one sentence, which part of the loop it serves — **perform, capture, learn, or guide** — or it doesn't ship. The second question: *does it serve the instrument or the ego?* A feature that makes the system more surprising inside its limits ships. A feature that makes the limits fuzzier doesn't.

## Taste: versioned, inspectable, trained on keeps

Taste is a first-class citizen of this system:

- The **keep/pass ledger** records which renders you kept and which you passed on.
- The **taste model** trains on kept renders only — never clicks, never anyone else's work.
- Taste ships as **cheap exported artifacts** (`taste.json`, measured cost tiers, golden embeddings) that the live instrument enforces from. No model runs in the frame loop.

**Bake heavy, evaluate cheap.** All the heavy thinking — taste training, cost modeling, semantic golden tests — happens offline on the Mac Studio (Apple Silicon + MLX). The browser tab just reads the answers. See [The Curator Engine & MLX](MLX-Curator).

*Note: Davis never published a single formal manifesto. This one is a distilled working definition written for this project, and it governs the work order, the governor, and every PR.*
