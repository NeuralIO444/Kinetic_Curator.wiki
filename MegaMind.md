# MegaMind — a model of your own

Point KC-1 at your own local Ollama and the Mind trio — LOIS, Davis, and the taste voice — runs on **your** model instead of the built-in rules. The governing rule is Matt's: **local is not cloud.** Everything on this page runs on the performer's own machine; nothing here needs, or uses, a cloud model.

MegaMind shipped in five pieces, all merged to `main` in November 2026 (#1525–#1529). The repo's full reference is `docs/MEGAMIND.md`; this page is the tour.

## The five pieces

- **S1 — the link** (#1525). DEV panel → MEGAMIND tab: connect to Ollama, and KC-1 *measures* the model — cadence tier, vision and cloud badges, served context — never assumes. Cloud-served models are badged cloud and never recommended.
- **S2 — the persona wiring** (#1526). The adapter speaks kc-voice/1 to the linked model with cadence tiers (A: every eligible bar · B: phrase boundaries · C: section changes) and register hooks. The chain is one ask, in order: Ollama answers; on failure the same ask falls to Apple Intelligence where present, then to rules. Two consecutive real failures latch the fall — a dead model is not re-asked every bar.
- **S3 — LOIS vision** (#1527). Render judging and offspring pre-judging: a deliberate press sends each finalist's exact still bytes (hash re-verified before any ask) to the model's vision. Stage description runs through the same provider seam — describing is a separate press from speaking, and off by default. Judgements land in a ledger stamped as *not training labels*.
- **Embeddings** (#1528). Semantic search over the library plus a semantic novelty axis in the Look Explorer's miner. Pointers at cloud embedding endpoints are refused before any fetch — the slot is local or it is off.
- **Recaps** (#1529). A kept take can be retold from its own log: every line anchors to a recorded fact, enriched lines are re-walked against the log and discarded if they drift. The rules backend alone produces a complete recap — a model improves the telling, never invents the facts.

## Who answers, and the silence law

A connected Ollama answers. Unplugged, or after the failure latch, the trio falls back **silently** to Apple Intelligence where present, else to rules. No UI announces a switch; the personas score and order, they never gate or deal — that law predates the models and survives them.

## The House configuration (the one supported setup)

```
Model: qwen3-vl:8b-instruct, served by Ollama on your own machine
       (lighter machines: qwen3-vl:4b-instruct)
Endpoint: http://127.0.0.1:11434 — the only origin the CSP allows, no wildcards
Persona calls: think off · temperature 0 for verdicts · num_predict capped
Context: num_ctx pinned at 16,384 at connect and never varied
         keep_alive "30m", the model preloaded at connect
Ollama must trust this origin: restart it with OLLAMA_ORIGINS set to the
exact origin KC-1 is served from
```

Everything else you connect may work, but it is unsupported.

## Status

Code-complete on `main`. What remains is Matt's device-acceptance session on the Studio — the connect proof and the vision acceptance that close #1525–#1527. Apple Intelligence's vision is deliberately unmeasured: a probe is specified, and until it runs, nothing is claimed for it.
